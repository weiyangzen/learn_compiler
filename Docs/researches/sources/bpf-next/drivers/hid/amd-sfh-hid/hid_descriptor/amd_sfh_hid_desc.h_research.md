# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.h`
Packed C structs describing common, feature, and input report payloads for accelerometer, gyro, magnetometer, ALS, and HPD sensors, plus `enum desc_type` for size queries. Integration role is dual: these structs size the buffers in client init and define the binary layout copied into HID input/feature reports. Risk/study point: these are ABI-facing packed layouts, so field order and widths are effectively part of the HID contract.
