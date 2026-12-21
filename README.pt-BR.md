<h1 align="center">design-dna</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a> | Português (Brasil)
</p>

Uma skill para agentes de código que extrai, estrutura e aplica a identidade visual de um design como um "Design DNA" legível por máquina, em três dimensões: sistema de design (tokens mensuráveis), estilo de design (percepção qualitativa) e efeitos visuais.

![Exemplo: extrair o DNA visual de um site de referência (thekrakentraining.com) e aplicá-lo ao seu próprio conteúdo (deno.com).](docs/example-style-transfer.png)

## Pré-requisitos

- [Node.js](https://nodejs.org/) instalado
- Poder executar comandos `npx`

## Instalação

### Instalação rápida (recomendada)

```bash
npx skills add zanwei/design-dna
```

### Instalar em um agente específico

```bash
# Só no Cursor, sem perguntas, instalação global
npx skills add zanwei/design-dna -a cursor -g -y

# Só no Claude Code
npx skills add zanwei/design-dna -a claude-code -g -y
```

### Instalar a partir de um clone local

```bash
git clone https://github.com/zanwei/design-dna.git
npx skills add ./design-dna -y
```

### Listar as skills disponíveis

```bash
npx skills add zanwei/design-dna --list
```

## O que ela faz

| Dimensão | Papel |
|-----------|-----|
| **Sistema de design** | Tokens mensuráveis: cor, tipografia, espaçamento, layout, forma, elevação, movimento, componentes |
| **Estilo de design** | Percepção qualitativa: clima, linguagem visual, composição, estilo de imagem, sensação da interação, voz da marca |
| **Efeitos visuais** | Além do CSS comum: Canvas, WebGL, 3D, partículas, shaders, movimento ligado à rolagem, efeitos de cursor, animação SVG, glassmorphism etc. |

A skill conduz um fluxo de trabalho em **três fases**:

1. **Estruturar** — Apresenta o esquema completo e o significado de cada campo (veja `references/schema.md`).
2. **Analisar** — A partir de capturas de tela, imagens ou URLs, gera um perfil JSON completo (todos os campos preenchidos; conflitos entre referências anotados).
3. **Gerar** — Com o JSON do DNA e o seu conteúdo, implementa o design (por padrão: HTML/CSS/JS autocontido), seguindo `references/generation-guide.md`.

As fases podem ser usadas sozinhas ou encadeadas (por exemplo, Analisar → Gerar).

## Como funciona

Visão geral do fluxo (o GitHub renderiza o diagrama [Mermaid](https://github.blog/news-insights/product-news/github-now-supports-mermaid-diagrams-in-markdown/) abaixo):

```mermaid
flowchart LR
    A["Designs de referência<br/>Capturas · URLs · imagens<br/><br/>Qualquer design que você admira"]
    B["Design DNA JSON<br/>Especificação quantificada<br/><br/>Perfil estruturado"]
    C["Resultado final<br/>Implementação fiel<br/><br/>UI pronta para produção"]

    A -->|"Analisar — extrair cada propriedade visual"| B
    B -->|"Gerar — aplicar o DNA ao seu conteúdo"| C
    B -.-> D["Salvar · reutilizar · versionar"]
```

**Passo 1 — Reunir referências.** Junte capturas de tela, imagens ou URLs de sites no ar cujo visual você quer capturar. Dá para combinar várias referências; a skill identifica os padrões dominantes e anota as variações.

**Passo 2 — Extrair o DNA.** Entregue as referências ao agente. Ele inspeciona cada propriedade visual nas três dimensões e gera um Design DNA JSON completo e quantificado, sem campos vazios e sem chute. Esse JSON vira uma especificação de design portátil e reutilizável.

**Passo 3 — Gerar a partir do DNA.** Forneça o JSON do DNA junto com o seu próprio conteúdo. O agente produz implementações que reproduzem fielmente a linguagem de design original, adaptadas ao seu material.

O JSON do DNA é o artefato central. Depois de extraído, ele pode ser **versionado no git**, **compartilhado entre equipes**, **reutilizado em vários projetos** e **refinado aos poucos**, transformando um subjetivo "deixa igual àquele site" numa especificação precisa e reproduzível que qualquer agente consegue usar.

> [!TIP]
> **Enriquecer o visual.** Se a primeira versão ainda parecer pobre ou com pouco detalhe perto das referências, faça uma **rodada de polimento** de propósito: anexe de novo **as mesmas URLs ou capturas**. Isso diminui a distância entre um rascunho utilizável e um resultado rico e fiel à referência, sem recomeçar do zero.
>
> **Prompt:** **Comparando com a referência, revise hierarquia, ornamentação, ritmo tipográfico, movimento, materialidade e a UI como um todo — depois incorpore suas conclusões à implementação atual.**

## Medição determinística (opcional)

A percepção de cor dos LLMs tende a puxar para cores de paletas conhecidas: um rosa de marca como `#ff90e8` acaba "visto" como `#ec4899` (ΔE ≈ 29). Dois scripts opcionais tornam mensuráveis as fases Analisar e Gerar:

Os comandos manuais abaixo são para um clone local deste repositório. Rode-os a partir da raiz do clone:

```bash
npm install --prefix ./scripts

# Analisar: medir a paleta exata de uma captura de referência
node scripts/measure-colors.mjs reference.png > measured-colors.json

# Gerar: avaliar a captura da implementação contra a referência
node scripts/verify.mjs implementation.png measured-colors.json
```

Quando instalada como skill de agente pela instalação rápida, o agente deve localizar esses scripts a partir do diretório absoluto que contém o `SKILL.md` carregado; o usuário não precisa de uma pasta `scripts/` na raiz do projeto.

`measure-colors.mjs` roda um agrupamento k-means determinístico sobre os pixels reais (juntando o ruído do antialiasing por ΔE perceptual) e gera os hexadecimais exatos, a cobertura como frações `0..1`, os papéis de fundo/texto/destaque e o `k` do agrupamento. `verify.mjs` reaproveita o `k` registrado, mede de novo o resultado gerado e informa o ΔE de cada cor e o desvio de cobertura com limites de PASS/FAIL, dando ao agente um ciclo de autocorreção em vez de depender do olho do usuário. A skill instrui os agentes a usar os dois scripts automaticamente quando as referências são imagens; não precisa de chave de API.

Mesma referência (o hero do bun.sh), mesmo agente: reconstrução percebida versus reconstrução medida.

![Exemplo: reconstrução do hero do bun.sh a partir do estilo percebido versus tokens medidos. A reconstrução medida reproduz todos os tokens (verificação PASS, ΔE médio de 0.87); a percebida desvia o fundo quase preto para #000000 e o rosa da marca para o conhecido #ec4899 (FAIL, ΔE médio de 9.54).](docs/example-deterministic-measurement.png)

## Compatibilidade

Segue a [especificação Agent Skills](https://agentskills.io). Instalável com a [CLI `skills`](https://github.com/vercel-labs/skills) em todos os [agentes compatíveis](https://github.com/vercel-labs/skills#supported-agents), incluindo Cursor, Claude Code, Codex, GitHub Copilot e [mais 39](https://github.com/vercel-labs/skills#supported-agents).

## Contribuindo

Issues e pull requests são bem-vindos. Se mudar o comportamento da skill, atualize o `SKILL.md` e os arquivos afetados em `references/` para manter a skill coerente.

## Licença

MIT

## Histórico de estrelas

[![Gráfico do histórico de estrelas](https://api.star-history.com/svg?repos=zanwei/design-dna&type=Date)](https://star-history.com/#zanwei/design-dna&Date)
