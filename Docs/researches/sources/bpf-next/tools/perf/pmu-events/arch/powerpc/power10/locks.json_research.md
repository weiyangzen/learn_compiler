# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/locks.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/locks.json`
Provides a focused lock/acquire instrumentation slice for POWER10 centered on `LARX`/`STCX` behavior. Important symbols are `PM_STCX_FAIL_FIN`, `PM_STCX_FIN`, `PM_STCX_PASS_FIN`, and `PM_STCX_SUCCESS_CMPL`, which separate attempts, finish, pass, and a stricter success definition returned from the nest. Dependencies are PowerPC atomic reservation instructions and POWER10 PMU semantics. Integration role is diagnosing lock contention or failed conditional-store retry loops. Risk is assuming the four counters are simple subsets without checking wording; “finished,” “passed,” and “completed successfully from the nest” are different lifecycle points. Study note: pair with memory/marked files if you need latency or sampled-source context for lock traffic.
