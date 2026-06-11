# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-call.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-call.c`
- Purpose: Common call wrapper and generated syscall-style stubs for the OPAL firmware API, with optional tracepoint instrumentation.
- Important symbols/config: `opal_call()` disables interrupts around `__opal_call`, preserves MMU-off fast path, and marks SRR/HSRR clobber; `OPAL_CALL(name, opcode)` generates the long list of exported wrappers.
- Dependencies/integration: depends on the low-level assembly entry `__opal_call`, tracepoints under `CONFIG_TRACEPOINTS`, per-CPU recursion guard `opal_trace_depth`, and static key `opal_tracepoint_key`.
- Risks/study notes: this is the fundamental ABI boundary to firmware, so interrupt state and real-mode/MMU-off behavior matter more than normal function-call concerns. The trace recursion guard is necessary because tracing itself may trigger OPAL.
