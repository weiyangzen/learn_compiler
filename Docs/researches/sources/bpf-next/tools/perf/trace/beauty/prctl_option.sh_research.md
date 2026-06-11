# Research: sources/bpf-next/tools/perf/trace/beauty/prctl_option.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/prctl_option.sh`
Parses `prctl.h` to generate two arrays: top-level `PR_*` option names and `PR_SET_MM_*` sub-option names. It explicitly drops `PR_SET_PTRACER` from the first table, so anyone studying output coverage should treat the generated list as curated.
