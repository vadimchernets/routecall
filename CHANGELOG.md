# Changelog

## 0.1.7 — 2026-12-25

- README only: the catalogue is added from its raw address (https://raw.githubusercontent.com/vadimchernets/poly-a1-plugins/main/.claude-plugin/marketplace.json); the releases/latest/download address answers 403 in Claude Code 2.1.358. No skill changes.

## 0.1.6 — 2026-12-19

- Interface text in nine more languages (ar, bn, id, ur, sw, fil, vi, ha, am): `lang/<code>.json`, so all 20 languages of the Poly app are covered. No skill changes.

## 0.1.5 — 2026-11-10

- README only: the catalogue is added from its release file (https://github.com/vadimchernets/poly-a1-plugins/releases/latest/download/marketplace.json), so every install counts as a download of the release; the raw address stays as the fallback. A line asks for a star. No skill changes.

## 0.1.4 — 2026-10-19

- Interface text in eleven languages (de, fr, hi, ja, ko, zh added next to en, es, pt, ru, uk): `lang/<code>.json` for every language of the app.

## 0.1.3 — 2026-10-03

- Wording: no disclaimers. README states what `local load` measures; the low-memory note of `local` names what
  such a machine runs and where the agent lead starts.
- Tests: a tone check reddens on disclaimers, excuses and apologies in what people read (five languages).

## 0.1.2 — 2026-10-03

- README: the Zenodo DOI badge (the concept DOI always points to the latest version).

## 0.1.1 — 2026-10-03

- Zenodo DOI: the repository is archived on Zenodo; this release is the first one it records (same content as 0.1.0).

## 0.1.0 — 2026-10-02

- First release: `advisor`, `profile` (glm, kimi, deepseek, qwen, minimax, mimo, local, local-red), `key`, `window`,
  `crew`, `local`, `local load`, `gateway`, `server` and `doctor`; one skill, no hooks.
- `data/endpoints.json`: each vendor's Anthropic-compatible address, key variable and model names, with page and day.
- `data/crew.json`, `data/gateways.json` (LiteLLM at least 1.83.0, never 1.82.7 or 1.82.8), `data/local-models.json`.
- Reads the shared `company-ai-policy.json`: `allowed_providers`, `deny_providers`, `profiles`
  (`us-federal-contractor`, `us-dod-strict`), `red_paths`, `max_usd_per_day`, `language`.
- `profile local-red` is the one window that opens the red folders: no deny rule for them (it would win over
  every level), the folders as `additionalDirectories`, no web tools, `--strict-mcp-config`, and the mark
  `ROUTECALL_WINDOW=local-red` for gatecall's hook. Every other window keeps them denied.
- A local window talks to the server that answered (LM Studio on 1234, llama-swap on 8080), not always to Ollama's port.
