# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0.h`
Purpose: common SMU v13 interface, adding richer DPM/power context state and many helper prototypes for modern ASICs. Important symbols are decode helpers/macros (`SMUQ10_*`, `DECODE_*`), DPM/power structs, `pmfw_decoded_link_*` externs, and `smu_v13_0_*` APIs for resets, VCN/JPEG enablement, PPT retrieval, UCLK shadow, and OD editing. Integration role is the main driver-side abstraction for v13 ASICs; risks are reliance on external decode arrays and many versioned behaviors being hidden behind one shared prototype set.
