# Research: sources/bpf-next/drivers/scsi/fnic/vnic_dev.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_dev.h`
Purpose: public vNIC device API and common ring/MMIO portability helpers. Important symbols: extensive symbol-renaming macros for built-in FNIC/ENIC coexistence, `VNIC_PADDR_TARGET`, fallback `readq()`/`writeq()`, `enum vnic_dev_intr_mode`, `struct vnic_dev_bar`, `struct vnic_dev_ring`, and all exported function prototypes. Dependencies/integration: included by all queue/interrupt/control modules. Risks/study notes: macro alias `#define vnic_dev_desc_ring_size fnic_dev_desc_ring_siz` appears truncated and is suspicious; if intentional, it must match some external symbol name exactly, otherwise it is a latent build/link hazard.
