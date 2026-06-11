# Research: sources/bpf-next/tools/perf/trace/beauty/statx_mask.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/statx_mask.sh`
Parses `linux/stat.h` to generate the `STATX_*` field mask table, explicitly skipping composite/deprecated masks (`STATX_ALL`, `STATX_BASIC_STATS`) and `STATX_ATTR_*` attribute bits. That exclusion is important when studying output: this table represents request-mask bits, not attribute-result bits.
