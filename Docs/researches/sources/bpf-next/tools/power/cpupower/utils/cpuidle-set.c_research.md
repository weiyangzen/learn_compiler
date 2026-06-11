# Research: sources/bpf-next/tools/power/cpupower/utils/cpuidle-set.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpuidle-set.c`
Implements `cpupower idle-set`, enabling/disabling individual idle states, re-enabling all states, or toggling states by latency threshold. Key controls are `--disable`, `--enable`, `--disable-by-latency`, and `--enable-all`, with `cpuidle_state_disable`, `cpuidle_is_state_disabled`, and `cpuidle_state_latency` doing the actual work. It depends on CPU selection and online detection from shared helpers. Integration role is direct sysfs-backed state mutation for cpuidle policy experimentation. Risks: control flow is dense and mostly exits on parse failures; indentation is misleading in a few `printf` branches; no dry-run or confirmation exists for broad state changes.
