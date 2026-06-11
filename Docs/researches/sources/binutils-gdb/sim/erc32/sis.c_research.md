# Research: sources/binutils-gdb/sim/erc32/sis.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/sis.c`
- Purpose: standalone SIS executable entry point and interactive execution loop.
- Important symbols/config: its own `run_sim` loop, `main`, readline/history integration, CLI option parsing (`-c`, `-freq`, `-sparclite`, UART/device flags, etc.), and status reporting around `exec_cmd`.
- Dependencies/integration: reuses global state and helpers from `func.c`, `erc32.c`, and `exec.c`; uses GNU readline for command history/editing.
- Risks: this maintains a second execution loop distinct from `interf.c`; only the last non-option filename is kept in `lfile`; some startup/reporting paths are standalone-only and can diverge from the GDB adapter.
- Study notes: disassembly/history/breakpoint checks are only enabled when needed (`deb` flag), so standalone tracing overhead is conditional.
