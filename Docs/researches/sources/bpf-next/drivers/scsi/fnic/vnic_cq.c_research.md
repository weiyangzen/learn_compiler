# Research: sources/bpf-next/drivers/scsi/fnic/vnic_cq.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_cq.c`
Purpose: allocation, initialization, reset, and teardown of vNIC completion queues. Important symbols: `vnic_cq_alloc()` binds a `RES_TYPE_CQ` MMIO resource and allocates a descriptor ring; `vnic_cq_init()` programs hardware registers; `vnic_cq_clean()` resets software indices and clears ring memory; `vnic_cq_free()` releases DMA memory and drops the control pointer. Dependencies/integration: built on generic ring helpers in `vnic_dev.c` and register layout from `vnic_cq.h`; used by higher-level FNIC queue setup. Risks/study notes: assumes register writes are sufficient ordering for device bring-up beyond the `writeq`/`iowrite32` sequence; failure paths are minimal and expect caller-managed lifecycle.
