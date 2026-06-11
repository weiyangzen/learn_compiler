# Research: sources/bpf-next/arch/powerpc/kernel/syscall.c

Source group: `group-000825-aba98c442e03`
Grouped report: `Docs/researches/groups/group-000825-aba98c442e03_research.md`

## `sources/bpf-next/arch/powerpc/kernel/syscall.c`
- Purpose: main PowerPC syscall exception handler from trap entry to dispatch.
- Important symbols/config: `system_call_exception()`. Handles KUAP/KUEP setup, context tracking, random kernel stack offset, TM abort-on-syscall semantics, syscall tracing, compat/native dispatch, and unsupported `scv` handling.
- Dependencies: trap/interrupt helpers, `sys_call_table`/`compat_sys_call_table`, thread flags, TM helpers, KUAP/PKEY SPR manipulation, and generic tracing/seccomp entry helpers.
- Integration role: central runtime dispatcher between low-level exception entry code and per-syscall handlers.
- Risks: security-critical state transitions happen here: user/kernel protection keys, irq state reconciliation, speculative barriers, and compat argument truncation. TM special-casing must stay aligned with return-path behavior.
- Study notes: read it as phases: reconcile entry state, sanitize/protect kernel, optionally trace/filter, then choose compat vs native call ABI.
