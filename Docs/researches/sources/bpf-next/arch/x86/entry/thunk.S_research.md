# Research: sources/bpf-next/arch/x86/entry/thunk.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/thunk.S`
- Purpose and key symbols: tiny thunk wrappers created by the `THUNK` macro for `preempt_schedule` and `preempt_schedule_notrace`, exported for external callers.
- Dependencies, integration, risks, study notes: depends on `calling.h` thunk machinery and lives in low-level entry code to preserve register allocation assumptions around inline asm; low complexity, but symbol/export names matter to callers and unwind/instrumentation expectations.
