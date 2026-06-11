# Research: sources/bpf-next/tools/perf/trace/beauty/fadvise.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fadvise.sh`
Purpose: generator for `POSIX_FADV_*` advice names. It scrapes `fadvise.h`, sorts by numeric value, and explicitly filters out s390-specific `DONTNEED`/`NOREUSE` oddities; the comments acknowledge this as a hack and a portability risk for cross-arch trace decoding.
