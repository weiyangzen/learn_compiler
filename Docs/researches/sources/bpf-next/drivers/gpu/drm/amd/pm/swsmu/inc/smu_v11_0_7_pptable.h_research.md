# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_7_pptable.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_7_pptable.h`
Purpose: packed PowerPlay table format for SMU 11.0.7-class ASICs, including OverDrive and power-saving clock metadata ahead of `PPTable_t`. Important symbols are platform-cap bits, OD feature/setting enums, `smu_11_0_7_overdrive_table`, `smu_11_0_7_power_saving_clock_table`, and `smu_11_0_7_powerplay_table`; dependencies include `atom_common_table_header` and `PPTable_t` from other headers. Integration role is BIOS/driver table parsing and serialization; main risks are binary-layout fragility and manual feature-count/setting-count consistency.
