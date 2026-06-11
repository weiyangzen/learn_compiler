# Research: sources/bpf-next/tools/perf/tests/shell/test_arm_spe_fork.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_arm_spe_fork.sh`
Simple liveness regression for Arm SPE with forking workloads. It records `perf test -w sqrtloop 10` under `arm_spe/period=65536/ -vvv`, samples the growing log file line count over one second, then kills perf and treats a stagnant log as a hang. Dependencies are Arm SPE and verbose perf logging. Integration role is specifically to catch deadlock/hang behavior around forks rather than output correctness. Risk: it is heuristic and time-based.
