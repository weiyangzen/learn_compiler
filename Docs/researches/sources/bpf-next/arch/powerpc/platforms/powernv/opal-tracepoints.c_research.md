# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-tracepoints.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-tracepoints.c`
- Purpose: controls OPAL call tracepoint enablement and emits guarded entry/exit trace events without recursion.
- Important symbols/config: `opal_tracepoint_key` or `opal_tracepoint_refcount`, `opal_tracepoint_regfunc()/unregfunc()`, per-CPU `opal_trace_depth`, `__trace_opal_entry()`, `__trace_opal_exit()`.
- Dependencies: jump labels or TOC-resident refcount, per-CPU state, `trace_opal_entry/exit()` tracepoints.
- Integration role: low-level instrumentation hook for OPAL call wrappers/assembly paths.
- Risks: entry/exit deliberately disable local IRQs and manipulate preemption asymmetrically around trace calls; correctness depends on pairing and recursion depth discipline.
- Study notes: non-`CONFIG_JUMP_LABEL` build optimizes for a single TOC load instead of static keys.
