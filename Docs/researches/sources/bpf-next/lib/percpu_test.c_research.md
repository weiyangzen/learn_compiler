# Research: sources/bpf-next/lib/percpu_test.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/percpu_test.c`
Purpose: module self-test for low-level `this_cpu` / `__this_cpu` arithmetic semantics on signed and unsigned per-CPU variables.
Important symbols: `CHECK` macro compares a native variable and the per-CPU value against an expected result; `percpu_test_init()` performs a sequence of add/sub/inc/dec/sub_return operations under `preempt_disable()` and returns `-EAGAIN` so the module unloads immediately.
Dependencies: per-CPU primitives, warnings, module init/exit.
Integration role: validation aid for percpu operation correctness, especially tricky signed/unsigned wrap behavior.
Risks: it is a load-time test module, not a persistent runtime feature; failure surfaces through warnings rather than structured test reporting.
Study notes: the test intentionally exercises wraparound and type-promotion corners, e.g. `unsigned long` decrement to `ULONG_MAX` and `unsigned int` operands applied to signed counters.
