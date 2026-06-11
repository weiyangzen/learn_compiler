# Research: sources/binutils-gdb/sim/ppc/debug.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/debug.h`
Declares the `trace_options` enum, exported `ppc_trace[]`, and the simulator’s tracing/assertion macros. `TRACE`, `ITRACE`, `DTRACE`, `DITRACE`, and `PTRACE` prepend source/line or decoded-instruction/device context before printing; `ASSERT` routes failures through `error()`. Dependencies include `libiberty` for `lbasename`, plus external symbols like `itable`, `cia`, `me`, or `instance` expected in caller context. Risks/study notes: these macros are context-sensitive and can surprise readers because they assume local identifiers; trailing compile-time `TRACE_*` defines are compatibility glue and explicitly not wired into PPC-specific tracing logic.
