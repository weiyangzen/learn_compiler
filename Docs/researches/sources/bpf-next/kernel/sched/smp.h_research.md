# Research: sources/bpf-next/kernel/sched/smp.h

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/smp.h`
- Purpose: tiny SMP-facing scheduler header for cross-CPU wakeup/call-function helpers.
- Important symbols/configuration:
  - `sched_ttwu_pending(void *arg)` for processing pending wakeups.
  - `call_function_single_prep_ipi(int cpu)` for preparing a single-CPU IPI path.
  - `flush_smp_call_function_queue()` is real only under `CONFIG_SMP`, otherwise a no-op stub.
- Dependencies: only includes `<linux/types.h>`.
- Integration role: provides the minimal exported surface between the scheduler and generic SMP call-function machinery.
- Risks: behavior changes materially between SMP and non-SMP builds because one API becomes inert.
- Study notes: this file is an interface shim, not logic; the real behavior lives in other translation units.
