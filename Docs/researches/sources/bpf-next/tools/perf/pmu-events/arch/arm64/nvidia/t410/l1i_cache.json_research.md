# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1i_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1i_cache.json`
Defines T410 instruction-cache behavior with architected I-cache access/refill/hit/prefetch aliases and raw events for hardware-prefetch drops, refill-read, fill-buffer entries, invalidations, prefetch requests, and prefetch-first-hit cases. It integrates front-end cache and prefetch analysis at a finer granularity than the Monaka file. Risk: this file mixes access counters, refill counters, in-flight-buffer hits, and one-shot usefulness counters, so naive ratios can be misleading.
