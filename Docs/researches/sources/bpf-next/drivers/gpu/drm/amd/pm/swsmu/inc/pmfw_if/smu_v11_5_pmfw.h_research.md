# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_pmfw.h`
- Purpose: PMFW-side feature bitmap and scratch-register status layout for SMU v11.5.
- Important symbols/config: includes `smu11_driver_if_vangogh.h`; `FEATURE_*_BIT` defines 60 firmware features; `FwStatus_t` packs multiple MP1 scratch registers into C bitfields, exposing handler IDs, GFX/GFXOFF state, low-power state flags, and job handler state.
- Dependencies: explicit dependency on `smu11_driver_if_vangogh.h`; `#pragma pack(push, 1)` indicates wire/register-layout sensitivity.
- Integration role: lets driver/firmware shared code interpret PMFW feature masks and scratch register contents consistently for Van Gogh-class parts.
- Risks: C bitfield layout is compiler-sensitive in general, though kernel builds assume stable ABI here; any user-space reuse would be risky. `ENABLE_DEBUG_FEATURES` changes compilation environment if consumed elsewhere.
- Study notes: this is not a command table; it is status/feature metadata. The comments mapping fields to `MP1_EXT_SCRATCH*` registers are the main value.
