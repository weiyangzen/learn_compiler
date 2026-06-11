# Research: sources/binutils-gdb/sim/ppc/debug.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/debug.c`
Implements runtime trace-option parsing and usage display for the PPC simulator. Main symbols are global `ppc_trace[]`, the `trace_description` table mapping enum values to CLI strings/descriptions, `trace_option()` for enabling by name/number/all, and `trace_usage()` for terse vs verbose help output. Integration is with `debug.h` macros and generic `printf_filtered`/`error` infrastructure. Risks/study notes: several device entries omit descriptions but compile via struct zero-initialization; numeric fallback uses `strtoul`; `all` excludes `trace_dump_device_tree` to avoid accidental exit-triggering behavior.
