# Ecosystem integrations

Where Trustabl Forge fits in the agent ecosystem, and where to find it listed.

Forge writes a pre-coding reliability skill for your repository. It reads the dependency manifests (`package.json`,
`pyproject.toml`, `requirements.txt`, `go.mod` and others), finds the agent SDKs the repository uses, and builds a
`SKILL.md` from Trustabl's detection rules for exactly those SDKs. An agent that reads the skill applies the rules
while it writes code.

---

## Where Forge is listed

The main directories and marketplaces. Skill directories, MCP indexers, package registries and curated lists are in
[`listings.md`](listings.md).

| Directory | Status |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/modelcontextprotocol-white.svg"><img src="assets/partners/modelcontextprotocol.svg" height="16" alt=""></picture> [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=agent-reliability-skills) | **Listed** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/github-white.svg"><img src="assets/partners/github.svg" height="16" alt=""></picture> [GitHub MCP Registry](https://github.com/mcp/trustabl/agent-reliability-skills) | **Listed** |
| <img src="assets/partners/claude.svg" height="16" alt=""> [Claude Directory](https://claude.ai/customize/plugins/id/06d25ee9-4219-4cda-8ae9-11a5052aac75%40anthropic-plugin-directory) | **Listed** since 18 Dec 2026 |
| <img src="assets/partners/claude.svg" height="16" alt=""> Claude Directory, code execution | In review |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/cursor-white.svg"><img src="assets/partners/cursor.svg" height="16" alt=""></picture> [Cursor Directory](https://grok-build.directory/plugins/agent-reliability-skills) (now Grok Build Directory) | **Listed** |
| <img src="assets/partners/hol.png" height="16" alt=""> [HOL Registry](https://hol.org/registry/plugins/io.github.trustabl%2Fagent-reliability-skills) | **Listed** |
| <img src="assets/partners/npm.svg" height="16" alt=""> [npm](https://www.npmjs.com/package/@trustabl/agent-reliability-skills) | **Published** (pre-release) |
| <img src="assets/partners/pypi.svg" height="16" alt=""> [PyPI](https://pypi.org/project/pydantic-ai-agent-reliability-skills/) (Pydantic AI capability) | **Published** |

---

## Agent frameworks

Forge builds the skill for whichever of these SDKs a repository uses. The rules come from the same rule packs the
[Analyzer](https://github.com/trustabl/agent-reliability-analyzer/blob/main/docs/integrations.md) scans with.

| SDK |
|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/anthropic-white.svg"><img src="assets/partners/anthropic.svg" height="16" alt=""></picture> **Claude Agent SDK** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/openai-white.svg"><img src="assets/partners/openai.svg" height="16" alt=""></picture> **OpenAI Agents SDK** |
| <img src="assets/partners/google.svg" height="16" alt=""> **Google ADK** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/modelcontextprotocol-white.svg"><img src="assets/partners/modelcontextprotocol.svg" height="16" alt=""></picture> **MCP** |
| <img src="assets/partners/langchain.svg" height="16" alt=""> **LangChain and LangGraph** |
| <img src="assets/partners/crewai.svg" height="16" alt=""> **CrewAI** |
| <img src="assets/partners/pydantic.svg" height="16" alt=""> **Pydantic AI** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/vercel-white.svg"><img src="assets/partners/vercel.svg" height="16" alt=""></picture> **Vercel AI SDK** |
| <img src="assets/partners/ag2.png" height="16" alt=""> **AutoGen** |

---

## Coding agents

| Surface | How |
|---|---|
| <img src="assets/partners/claude.svg" height="16" alt=""> **Claude Code** | Plugin from the Claude Directory, or the MCP server |
| <img src="assets/partners/claude.svg" height="16" alt=""> **Claude Desktop** | MCP server; name the repository when you ask |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/partners/cursor-white.svg"><img src="assets/partners/cursor.svg" height="16" alt=""></picture> **Cursor** | Plugin from the Cursor Directory, or the MCP server |
| <img src="assets/partners/pydantic.svg" height="16" alt=""> **Pydantic AI** | A capability your agent calls, from [PyPI](https://pypi.org/project/pydantic-ai-agent-reliability-skills/) |
| <img src="assets/partners/npm.svg" height="16" alt=""> **Code execution** | [npm package](https://www.npmjs.com/package/@trustabl/code-execution-agent-reliability-skills) your agent's code calls |
| **Codex, Gemini CLI and other skill readers** | The Forge skill, via the [skills CLI](https://skills.sh/trustabl/agent-reliability-skills) |

---

## CI

| Surface | How |
|---|---|
| <img src="assets/partners/githubactions.svg" height="16" alt=""> **GitHub Actions** | [Marketplace action](https://github.com/marketplace/actions/trustabl-forge-pre-coding-reliability-skill): keep the skill fresh on every push |
| **Any other CI** | Run `trustabl forge` in a shell step |

Analyzer and Probe have their own pages:
[Analyzer](https://github.com/trustabl/agent-reliability-analyzer/blob/main/docs/integrations.md) ·
[Probe](https://github.com/trustabl/agent-network-access-probe/blob/main/docs/integrations.md).
