# Research: sources/bpf-next/drivers/scsi/snic/cq_desc.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/cq_desc.h`
- Purpose: defines the generic 16-byte completion queue descriptor format and decode helper shared by SNIC/vNIC completion rings.
- Important symbols/deps: `struct cq_desc`, `enum cq_desc_types`, bit masks/shifts, and `cq_desc_dec()`; depends on little-endian fields and `rmb()` to honor hardware’s “color bit written last” contract.
- Risks/study notes: the memory barrier is central to correctness; any consumer that bypasses `cq_desc_dec()` risks stale descriptor reads.
