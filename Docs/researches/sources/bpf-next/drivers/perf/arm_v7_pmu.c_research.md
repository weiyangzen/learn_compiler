# Research: sources/bpf-next/drivers/perf/arm_v7_pmu.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_v7_pmu.c`
- Purpose: ARMv7 PMU backend family for Cortex-A5/A7/A8/A9/A12/A15/A17 plus Qualcomm Krait/Scorpion variants, including generic PMUv1/PMUv2 sysfs event sets and several vendor-specific raw event encodings.
- Important symbols/config: many per-core `*_perf_map`/`*_perf_cache_map` tables; PMUv1 vs PMUv2 sysfs `events` groups and `format` group (`event=config:0-7`); generic PMNC helpers manage event select, counter enable, interrupt flags, and filter bits (`ARMV7_EXCLUDE_*`, `ARMV7_INCLUDE_HYP`); Krait/Scorpion add PMRESR/LPM region-group programming and extra allocator constraints.
- Dependencies/integration: built on the common `arm_pmu` core; probe reads supported counter count via `armv7_probe_num_events()` on a matching CPU; DT compatibles choose the backend; Qualcomm paths also touch VFP/CPACR state to program Venum event regions.
- Risks/study notes: generic ARMv7 path is straightforward, but Krait/Scorpion raw encodings are composite (`0xNRCCG`) and allocation must reserve both a hardware counter and a region/group slot in `used_mask`; PMUv2-only mode filters are attached via `set_event_filter`; as with ARMv6, overflow handling assumes non-NMI context because it calls `irq_work_run()` directly.
