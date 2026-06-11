# Research: sources/bpf-next/tools/perf/tests/shell/test_arm_spe.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_arm_spe.sh`
Arm SPE trace smoke tests for snapshot, system-wide, and discard modes. It records `arm_spe//` traces, checks synthesized sample types via `perf script`, checks report output via `perf report`, and for discard mode ensures no AUX/AUXTRACE events remain when `discard` is enabled. Dependencies are `arm_spe_*` PMUs, optional discard format support, and system-wide recordability. Integration role is hardware-specific coverage for SPE recording and sample synthesis. Risk: sample presence depends on workload and hardware support.
