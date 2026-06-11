# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_pmfw.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_pmfw.h`
- Purpose: PMFW feature map and scratch-status layout for SMU v11.8.
- Important symbols/config: 64 feature bits with paired `FEATURE_*_MASK` helpers; `FwStatus_t` exposes current/target DPM levels for multiple clocks plus `FeatureStatus[NUM_FEATURES / 32]`.
- Dependencies: packed bitfield struct, standard integer types only.
- Integration role: firmware status contract for reading current/target levels and enabled features, likely for server/HPC-style parts.
- Risks: mask macros use plain `1 << bit`, which is only safe for low bits here because masks are only defined for selected bits <32; extending that pattern above bit 31 would break.
- Study notes: this header is unusually register-state-oriented. `FeatureStatus` provides a more direct runtime feature snapshot than earlier scratch layouts.
