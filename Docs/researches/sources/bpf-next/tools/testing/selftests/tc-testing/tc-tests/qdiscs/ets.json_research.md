# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/ets.json

Source group: `group-004671-0b3b079af42e`
Grouped report: `Docs/researches/groups/group-004671-0b3b079af42e_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/ets.json`
Purpose: extensive parser and class-behavior coverage for `ets`, including band count, strict bands, weighted quanta, priomap construction, class inspection, class mutation, and many invalid combinations. Important symbols are `bands`, `strict`, `quanta`, 16-entry `priomap`, class-level `quantum` change, and `netdevsim` offload with a near-`u32` wraparound quanta sum. Dependencies: mostly `nsPlugin`; one offload case also uses sysfs `netdevsim` and `$ETHTOOL -K ... hw-tc-offload on`. Integration role: defines the visible ABI for ETS’s parameter-combination rules and per-band class exposure. Risks/study notes: this file is dense with parser boundary tests; many failures distinguish exit code `1` from `2/255`, so user-space validation vs lower-level rejection matters.
