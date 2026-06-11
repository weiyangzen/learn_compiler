# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_report_desc.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_report_desc.h`
Static byte arrays for HID report descriptors of supported sensor types. It encodes the HID usages, collections, report IDs, logical/physical ranges, feature properties, and input report fields for accel/gyro/magnetometer/ALS/HPD. Integration role is to provide the exact descriptors parsed by HID core through `amdtp_hid_parse()`. Risk/study point: this is low-level binary ABI; the code later assumes specific report IDs and field semantics, so descriptor edits must stay consistent with `*_input_report`/`*_feature_report` structs and generated data.
