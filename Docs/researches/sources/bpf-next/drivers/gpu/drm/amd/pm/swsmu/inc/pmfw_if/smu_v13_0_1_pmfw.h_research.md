# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_1_pmfw.h`
- Purpose: PMFW feature map and scratch-register layout for SMU v13.0.1.
- Important symbols/config: includes `smu13_driver_if_yellow_carp.h`; 61 `FEATURE_*_BIT` values; `FwStatus_t` exposes GFXOFF, CPU/VDDOFF/whisper/Z-state/D-state state plus pending PMI/reset/PC6 conditions.
- Dependencies: explicit dependency on Yellow Carp driver-if header; packed bitfield layout.
- Integration role: shared state description for firmware/driver coordination on this APU generation.
- Risks: comments note reordered semantics (`FEATURE_DF_LIGHT_CSTATE`), so feature-bit reuse across close generations is unsafe. Bitfield interpretation depends on exact compiler/kernel conventions.
- Study notes: compare against v11.5 and v13.0.4 PMFW headers; the same conceptual scratch registers accumulate more power-state flags over time.
