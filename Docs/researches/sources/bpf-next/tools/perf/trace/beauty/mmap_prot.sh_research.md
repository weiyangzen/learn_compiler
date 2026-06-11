# Research: sources/bpf-next/tools/perf/trace/beauty/mmap_prot.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/mmap_prot.sh`
Produces `mmap_prot[]` from generic and arch `mman.h`, excluding `PROT_NONE` so zero can be treated specially at runtime. It mirrors the flag-table convention used elsewhere (`ilog2(bit)+1`) and emits fallback defines, with the same fragility around header include patterns and regex-based extraction.
