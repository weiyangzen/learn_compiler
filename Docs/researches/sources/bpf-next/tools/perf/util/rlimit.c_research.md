# Research: sources/bpf-next/tools/perf/util/rlimit.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/rlimit.c`
- Purpose: raises process resource limits used by perf/BPF workflows.
- Important symbols: `rlimit__bump_memlock()` and `rlimit__increase_nofile()`.
- Dependencies/config: libc `getrlimit/setrlimit`, perf debug logging, enum `rlimit_action`.
- Integration role: defensive runtime setup so perf can create larger BPF maps and more file descriptors.
- Risks: memlock bump uses coarse multiply/divide heuristics rather than requested target sizes; failures are mostly silent except debug logs; `errno` is preserved deliberately in `rlimit__increase_nofile()`.
- Study notes: `rlimit__increase_nofile()` advances state through `NO_CHANGE -> SET_TO_MAX -> INCREASED_MAX`, allowing repeated escalation attempts.
