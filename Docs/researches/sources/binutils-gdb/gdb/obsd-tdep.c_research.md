# Research: sources/binutils-gdb/gdb/obsd-tdep.c

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/obsd-tdep.c`
Purpose: OpenBSD target-dependent ABI glue for solib resolver skipping, signal-number mapping, and auxv parsing. Important symbols: `obsd_skip_solib_resolver`, `obsd_gdb_signal_from_target`, `obsd_gdb_signal_to_target`, `obsd_init_abi`, and the local OpenBSD signal enum. Dependencies/integration: plugs into `gdbarch` via `set_gdbarch_*` hooks and uses minimal-symbol lookup plus generic SVR4 auxv parsing. Risks/study notes: signal tables are hand-maintained mappings; missing/unhandled signals fall back to `UNKNOWN`/`-1`.
