# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock_trace.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock_trace.h`
- Purpose: tracepoint definitions for pseudo-lock measurement output.
- Important symbols: `pseudo_lock_mem_latency`, `pseudo_lock_l2`, `pseudo_lock_l3`.
- Dependencies/integration: included by `pseudo_lock.c` with `CREATE_TRACE_POINTS`; `define_trace.h` requires the Makefile include-path tweak.
- Risks/study notes: tracing is the only exported observation path here, so event field names/semantics are effectively tooling-facing ABI.
