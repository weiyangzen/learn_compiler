# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a76/cache.json`
Purpose: broad A76 cache and TLB event map spanning L1/L2/L3, LL cache, and table walks. Important symbols include high-level refill/access/writeback events plus finer-grain read/write/inner/outer/victim/clean/invalidation variants such as `L1D_CACHE_REFILL_INNER`, `L2D_CACHE_WB_VICTIM`, and `DTLB_WALK`. Integration is as a dense standard-event alias set for perf cache metrics; risk is uneven metadata quality because the first half is documented while many trailing entries are name-only, so semantic precision depends on external architectural definitions.
