# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v15_0.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v15_0.h`
Purpose: shared SMU v15 interface, extending the common DPM model with GL2 clock support and driver-interface version constants. Important symbols are `SMU15_DRIVER_IF_VERSION_*`, decode macros, DPM/power structs, and `smu_v15_0_*` prototypes for the same lifecycle/control surface seen in v13/v14. Integration role is the entry point for SMU 15 ASIC-specific code; risks include duplicate `FEATURE_MASK` macro definition in the same header and hard-coded interface version constants that must match firmware.
