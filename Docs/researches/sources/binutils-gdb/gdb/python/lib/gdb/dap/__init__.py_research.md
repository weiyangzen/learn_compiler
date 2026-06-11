# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/__init__.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/__init__.py`
- Purpose: DAP package entrypoint that imports all request-handler modules for registration side effects and bootstraps the DAP server/interpreter hooks.
- Important symbols/config: `run()` rewires stdio, disables pagination, forces full Python stack printing, and creates global `server = Server(...)`; `pre_command_loop()` starts the DAP thread once and logs version/configuration.
- Dependencies/integration/risks: relies on `startup` being imported first and on module import side effects from `.breakpoint`, `.bt`, `.launch`, etc.; the descriptor juggling (`dup`, `dup2`, pipe, `/dev/null`) is central ABI/runtime plumbing and is sensitive to host FD semantics, especially on Windows vs Unix.
