# Research: sources/bpf-next/drivers/vfio/pci/pds/cmds.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/cmds.c`
Purpose: wraps PDS firmware/adminq commands for VF migration, suspend/resume, save/restore state DMA, host-status signaling, and dirty-tracking control. Important symbols: `pds_vfio_client_adminq_cmd`, suspend wait loop, DMA map/unmap for LM files, `pds_vfio_get/set_lm_state_cmd`, and dirty commands (`status/enable/disable/seq_ack`). Dependencies/integration: depends on PDS core/adminq client registration APIs, scatterlist DMA mapping, and `struct pds_vfio_pci_device` state prepared by higher layers. Risks/study notes: firmware-facing DMA SGL setup is failure-prone; suspend is asynchronous and polled with timeout; dirty tracking currently assumes SEQ_ACK bitmap support only.
