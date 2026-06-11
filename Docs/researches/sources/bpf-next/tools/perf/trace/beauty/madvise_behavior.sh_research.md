# Research: sources/bpf-next/tools/perf/trace/beauty/madvise_behavior.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/madvise_behavior.sh`
Generates the `MADV_*` advice name array from `asm-generic/mman-common.h`, sorted numerically for direct index lookup. The script is simple and portable, but it assumes decimal macro values and stable preprocessor formatting.
