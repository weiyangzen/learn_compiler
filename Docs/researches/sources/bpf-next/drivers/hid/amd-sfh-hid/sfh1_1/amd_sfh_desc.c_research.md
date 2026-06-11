# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_desc.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_desc.c`
SFH 1.1-specific descriptor/report generator. It mirrors the legacy generator but uses `ACCEL_IDX`/`GYRO_IDX`/etc., reads sensor data from `vsbase` IO memory, adds `amd_sfh_float_to_int()` for firmware float conversion, and conditionally populates ALS chromaticity/color-temperature fields based on feature bits. Integration role is to plug 1.1 descriptor and input logic into `amd_mp2_ops` via `amd_sfh1_1_set_desc_ops()`. Risk/study point: 1.1 data interpretation is materially different from legacy DMA buffer scaling, so bugs will be version-specific and hard to spot without knowing which path is active.
