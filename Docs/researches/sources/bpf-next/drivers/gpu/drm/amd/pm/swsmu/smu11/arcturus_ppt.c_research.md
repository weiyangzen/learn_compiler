# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.c

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.c`
Purpose: Arcturus-specific PPT implementation that binds SMU v11 common services to Arcturus firmware tables, sensors, clocks, fan control, power profiles, I2C, BACO/XGMI policy, and GPU metrics export. Important symbols include mapping tables (`arcturus_message_map`, `arcturus_clk_map`, `arcturus_feature_mask_map`, etc.), lifecycle helpers (`arcturus_tables_init`, `arcturus_setup_pptable`), sensor/clock paths, custom profile tuning, software I2C transport, and final `arcturus_ppt_funcs`; dependencies span common SMU helpers (`smu_v11_0_*`, `smu_cmn_*`), Arcturus PMFW/PP headers, ATOMBIOS access, THM/NBIO registers, Linux I2C, and RAS/KFD hooks. Integration role is the concrete `pptable_funcs` provider for Arcturus; risks are firmware-version-gated behavior scattered through the file, register-level fan/I2C paths that are hardware-fragile, lots of manual unit conversions, and heavy reliance on table/mapping consistency for message IDs and metrics fields.
