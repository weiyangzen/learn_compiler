# Research: sources/bpf-next/tools/perf/trace/beauty/x86_arch_prctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/x86_arch_prctl.sh`
Generates three offsetted arrays for x86 `ARCH_*` prctl codes by grouping them into `0x1***`, `0x2***`, and `0x4***` ranges. This reduces sparsity in generated tables, but it assumes the numeric clustering in the header remains stable.
