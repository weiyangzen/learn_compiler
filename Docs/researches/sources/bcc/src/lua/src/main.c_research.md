# Research: sources/bcc/src/lua/src/main.c

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/src/main.c`
Purpose: standalone `bcc-lua` interpreter entrypoint that opens Lua, loads the `bcc` library, installs CLI globals, and executes the main chunk with traceback/error handling.

Important symbols/configuration: `docall()` wraps `lua_pcall` with a `traceback` function and SIGINT hook (`laction`/`lstop`). `pmain()` opens standard Lua libs, requires `"bcc"`, sets global `BCC_STANDALONE`, populates global `arg`, and calls the top-level chunk. `main()` requires `geteuid() == 0` and exits early otherwise.

Dependencies/integration: depends on Lua C API headers/libraries and a loadable `bcc` Lua module. This is the binary launcher for the Lua side of BCC.

Risks: root requirement is hardcoded, which simplifies privileged operations but blocks unprivileged use cases. `pmain()` calls `docall(L, 0, 1)` without obviously pushing a script/chunk in this file, so actual execution depends on how/where the initial chunk is placed by surrounding build/runtime logic.

Study notes: error reporting mirrors the stock Lua interpreter structure. Signal handling is cooperative via Lua hooks, not async-safe interruption of arbitrary C code.
