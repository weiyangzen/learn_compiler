# Research: sources/bcc/src/lua/src/squish.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/src/squish.lua`
Purpose: Lua script packer/bundler that reads a `squishy` manifest, resolves modules/resources/main files, and writes a single squashed output file.

Important symbols/configuration: parses short/long CLI options into `opts`; defines manifest DSL functions like `Module`, `Resource`, `AutoFetchURL`, `Main`, `Output`, `Option`, and `GetOption`. Resolves Lua modules using `package.path`/`package.cpath`, optionally fetches missing modules over HTTP, packs them into `package.preload`, optionally embeds resources/virtual IO, and appends main files.

Dependencies/integration: depends on filesystem IO, optional `socket.http`, and a `squishy` config file in `base_path`. This is build tooling, not runtime tracing logic.

Risks: extensive use of globals and direct `print` rebinding makes control flow loose. Module fetching over HTTP is opt-in but still security-sensitive. Resource embedding uses quoted string literals rather than long brackets, which is simpler but can inflate escaping overhead.

Study notes: the generated bundle can override `io.open`, `io.lines`, `dofile`, and `loadfile` when `virtual_io` is enabled. This script is effectively a custom packager for Lua distribution.
