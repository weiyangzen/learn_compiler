# Research: sources/bpf-next/drivers/scsi/snic/vnic_devcmd.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_devcmd.h`
- Purpose: defines the vNIC devcmd/devcmd2 command encoding, command numbers, status/error enums, notify structures, firmware-info structures, and result-ring layout.
- Important symbols/deps: `_CMDC*` encoding macros, `enum vnic_devcmd_cmd`, `struct vnic_devcmd`, `struct vnic_devcmd2`, `struct devcmd2_result`, and `struct vnic_devcmd_notify`.
- Risks/study notes: this is the main firmware command ABI; command numbers, bit encodings, and result-buffer formats must stay exact; `CMD_ENABLE` and `CMD_ENABLE_WAIT` intentionally share a numeric command with different wait semantics in software.
