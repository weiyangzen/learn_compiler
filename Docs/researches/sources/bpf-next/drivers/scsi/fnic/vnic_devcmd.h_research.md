# Research: sources/bpf-next/drivers/scsi/fnic/vnic_devcmd.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_devcmd.h`
Purpose: wire-format and opcode catalog for firmware device commands, notifications, and devcmd2 result rings. Important symbols/config: bitfield construction/decoding macros (`_CMDC*`, `_CMD_*`), the large `enum vnic_devcmd_cmd`, status/error enums, `struct vnic_devcmd`, `struct vnic_devcmd2`, `struct devcmd2_result`, and ring sizing constants (`DEVCMD2_RING_SIZE`, `DEVCMD2_DESC_SIZE`). Dependencies/integration: consumed directly by `vnic_dev.c` and indirectly by all control-plane logic needing firmware operations. Risks/study notes: this header is effectively a hardware/firmware ABI; changing enum values, argument semantics, or struct packing would break command transport. Study `CMD_NOTIFY`, `CMD_STATUS`, and `CMD_INITIALIZE_DEVCMD2` first when tracing bring-up.
