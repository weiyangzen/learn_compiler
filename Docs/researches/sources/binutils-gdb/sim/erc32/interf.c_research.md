# Research: sources/binutils-gdb/sim/erc32/interf.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/interf.c`
- Purpose: GDB-facing simulator adapter for ERC32/SIS, wrapping the core CPU/device model in the generic `sim/sim.h` interface.
- Important symbols/config: debugger `run_sim`, `sim_open`, `sim_close`, `sim_load`, `sim_create_inferior`, register/memory adapters, `sim_stop_reason`, and `flush_windows`; `sis_gdb_break` toggles special handling of the `ta 1`-style software breakpoint instruction `0x91d02001`.
- Dependencies/integration: depends on GDB/sim callback APIs, plus nearly all SIS core helpers from `sis.h`; uses `host_callback` for output and `gdb/signals.h` for stop mapping.
- Risks: this duplicates a second execution loop separate from `sis.c`, so behavior can drift; `flush_windows` mutates target memory/register state to aid GDB backtraces; `sim_fetch_register` returns `-1` rather than the requested length; command-line parsing is permissive and mostly side-effect driven.
- Study notes: `sim_write`/`sim_read` operate byte-by-byte and xor addresses with `EBT`, matching the standalone loader/display code’s endianness conventions.
