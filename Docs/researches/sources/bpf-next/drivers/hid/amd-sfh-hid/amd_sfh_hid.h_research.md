# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_hid.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_hid.h`
Shared HID-side data structures for the SFH bridge. `MAX_HID_DEVICES` is 7; `amdtp_cl_data` holds per-sensor descriptors, DMA/report buffers, sensor state arrays, HID device pointers, and work items; `amdtp_hid_data` is the per-HID-instance private block. Integration role is to connect client, transport, and LL driver code with fixed-size arrays keyed by enumeration order. Risk/study point: many arrays are parallel and index-based, so correctness depends on stable `sensor_idx[]`/`current_index` handling rather than explicit object ownership.
