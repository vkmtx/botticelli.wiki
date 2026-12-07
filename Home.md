**English** · [Português](Home-pt-BR)

<p align="center"><img src="assets/brand/emblem.jpg" width="420" alt="botticelli emblem: a scallop shell whose ribs are picture strips"></p>

<h1 align="center">botticelli</h1>

<p align="center"><em>Ex multis pulcherrima</em>: out of many, the most beautiful.</p>

botticelli is a visual reference engine for AI agents, delivered as an MCP server. An agent searches Pinterest (Are.na is next), drops the noise (template shops, low-res thumbnails, reposts), sees the survivors on one numbered contact sheet, saves the picks with their origin and palette, and builds a moodboard.

## v0.5.0 is out

Three lines install it. You need Node 22.19 or newer.

```sh
curl -fLO https://github.com/vkmtx/botticelli/releases/download/v0.5.0/botticelli-0.5.0.tgz
npm install -g ./botticelli-0.5.0.tgz
claude mcp add -s project botticelli -- botticelli
```

The full steps, Windows included, are in [Install](Install). The npm package is not published yet.

> **Status:** the Pinterest adapter, the pipeline, the library and the MCP server (thirteen tools) work and are tested, and an optional Pinterest [login](Login) is built. The Hunter repairs a broken Pinterest endpoint by itself, and the `health` tool checks every Capability ([Resilience](Resilience#hunter-and-health)). Are.na (M6) and the npm package (M7) are next. See the [Roadmap](Roadmap).

<p align="center"><img src="assets/examples/sheet.jpg" width="760" alt="A contact sheet: search results as numbered thumbnails in one grid"></p>

<p align="center"><sub>A real contact sheet. The agent looks at this one image, then picks by number.</sub></p>

## Start here, by role

| You are… | Start with | Then |
|---|---|---|
| **Using it** | [Install](Install), then [Getting started](Getting-Started) | [Tools](Tools), [Recipes](Recipes), [FAQ](FAQ), [Troubleshooting](Troubleshooting) |
| **Understanding it** | [Sources](Sources) and [Library and moodboards](Library-And-Moodboards) | [Configuration](Configuration), [Login](Login), [Resilience](Resilience), [Privacy and terms](Privacy-And-Terms), [Glossary](Glossary) |
| **Contributing** | [Architecture](Architecture) and [Contributing](Contributing) | [Writing a Source](Writing-A-Source), [Decisions](Decisions), [Releasing](Releasing) |

Also: [Roadmap](Roadmap), [Changelog](Changelog), [Security](Security), [Support](Support), [Visual identity](Brand), [Code of conduct](Code-Of-Conduct) and the domain terms in [CONTEXT](Context). The reasons behind big choices are in [Decisions](Decisions).

<p align="center"><img src="assets/plates/roadmap.jpg" width="760" alt="Charta Itineris: the roadmap as a Renaissance star chart, with milestones as medallions on the zodiac band"></p>

