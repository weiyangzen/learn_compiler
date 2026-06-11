# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet_types.h

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet_types.h`
- Purpose: migration packet protocol schema.
- Important symbols: `enum xe_sriov_packet_type`, packed `struct xe_sriov_packet_hdr`, and `struct xe_sriov_packet`.
- Integration role: defines the on-stream header plus in-memory tracking.
- Risks/study notes: header is packed ABI; `type` starts at 1 to expose uninitialized zero values.
