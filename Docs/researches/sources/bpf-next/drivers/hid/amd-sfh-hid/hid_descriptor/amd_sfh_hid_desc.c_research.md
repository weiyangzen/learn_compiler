# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/hid_descriptor/amd_sfh_hid_desc.c`
Descriptor/report generator for the non-1.1 SFH path. It maps sensor IDs to static report-descriptor blobs, sizes, feature report templates, and live input reports built from DMA buffers or MMIO registers, then installs those functions into `amd_mp2_ops` via `amd_sfh_set_desc_ops()`. Dependencies include descriptor headers, HID report structure definitions, and `amd_mp2_dev`/`amd_input_data`. Risks/study points: data conversion is simplistic integer scaling (`/1000`, `/100`), ALS/ACS and HPD use special register paths, and correctness depends on firmware memory layout matching the expected fixed field order.
