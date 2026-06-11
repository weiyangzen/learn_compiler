# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/hwpf.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/hwpf.json`
Defines Monaka hardware-prefetch request counters across cache levels: L1/L2/L3 stream, stride, target (`PFTGT`), other-cause, and `L1IHWPF_NEXTLINE_PF`. It depends only on raw encodings and complements cache files when analyzing prefetch activity. Risk: these are request counts, not usefulness or hit counters, so they should not be read as “good prefetches.”
