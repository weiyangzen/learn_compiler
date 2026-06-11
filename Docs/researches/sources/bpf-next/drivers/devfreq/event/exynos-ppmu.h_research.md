# Research: sources/bpf-next/drivers/devfreq/event/exynos-ppmu.h

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/exynos-ppmu.h`
- Hardware header for Exynos PPMU v1.1 and v2.0: declares counter IDs, event type enums, register offsets, PMNC bit definitions, and address macros like `PPMU_PMNCT(x)` / `PPMU_V2_CH_EVx_TYPE(x)`.
- Important configuration: v1 defaults include `PPMU_RO_DATA_CNT`/`PPMU_WO_DATA_CNT`; v2 uses different event encodings such as `PPMU_V2_EVT3_RW_DATA_CNT` and different register map locations.
- Study note: duplicated PMNC mask definitions for v1/v2 signal shared semantics; driver correctness around reset/enable sequences is tightly coupled to these constants.
