# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_preempt.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_preempt.c`
Purpose: look for FPU register corruption across preemption by running many worker threads that continually verify their loaded FPR state. Important configuration is `PREEMPT_TIME`, `THREAD_FACTOR`, thread-local `darray`, and coordination via `threads_starting` and `running`. Integration depends on `preempt_fpu()` from assembly and the common harness; study note is that this is probabilistic, so a pass is weaker evidence than a failure.
