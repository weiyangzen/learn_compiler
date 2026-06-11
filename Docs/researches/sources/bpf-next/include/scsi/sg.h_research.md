# Research: sources/bpf-next/include/scsi/sg.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/sg.h`
Purpose: userspace SCSI generic (sg) ABI definitions for SG_IO, scatter-gather, legacy `sg_header`, ioctl numbers, and status/result interpretation. Important symbols are `sg_io_hdr_t`, compat version `compat_sg_io_hdr`, transfer-direction constants, SG flags/info bits, `sg_scsi_id_t`, `sg_req_info_t`, the SG ioctl namespace, and legacy `sg_header`. Dependencies are minimal kernel/compiler and compat types, but this file is intentionally shared with userspace. Integration role: forms the stable passthrough ABI used by sg and SG_IO-capable block devices for raw SCSI commands. Risks/study notes: structure layout and ioctl numbers are ABI-critical; comments note obsolete fields/macros still preserved for compatibility (`DRIVER_SENSE`, old status encodings, `sg_header` path); defaults like queue depth, reserved buffer size, and timeout semantics are part of observed userspace behavior.
