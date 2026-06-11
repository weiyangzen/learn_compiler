# Research: sources/bpf-next/drivers/scsi/snic/vnic_dev.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_dev.h`
- Purpose: public vNIC device API and descriptor-ring definitions.
- Important symbols/deps: `struct vnic_dev_bar`, `struct vnic_dev_ring`, interrupt-mode enum, and exported alloc/cmd/notify/link/resource helpers; includes fallback `readq`/`writeq` for platforms lacking them.
- Risks/study notes: the compatibility `readq`/`writeq` helpers assume 32-bit split accesses are valid for the target MMIO layout.
