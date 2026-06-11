# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0_2_pptable.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0_2_pptable.h`
Purpose: newer SMU 14.0.2/14.0.3 packed PowerPlay and custom PowerPlay definitions with separate PMFW table offsets and dual overdrive tables. Important symbols are platform-cap extensions, `smu_14_0_2_overdrive_table`, `smu_14_0_2_powerplay_table`, `smu_14_0_2_custom_overdrive_table`, `smu_14_0_3_custom_powerplay_table`, and source enum `smu_14_0_3_pptable_source`; dependencies include `PPTable_t` and `CustomSkuTable_t`. Integration role is more complex table composition/offset metadata for firmware and PPGen tooling; biggest risks are offset/size field correctness and keeping 32-byte alignment requirements satisfied.
