# Research: sources/bpf-next/arch/sh/kernel/ptrace_32.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/ptrace_32.c`
- Purpose: full SH32 ptrace backend: regset views, legacy `PTRACE_PEEKUSR/POKEUSR`, user single-step via hardware breakpoints, and syscall trace enter/leave hooks.
- Integration: exports the authoritative `regoffset_table`, integrates with `perf_event` breakpoints through `ptrace_triggered()`, and emits syscall tracepoints/audit records. Risk/study: single-step is implemented with a ptrace-owned hardware breakpoint slot (`ptrace_bps[0]`), not software trap patching.
