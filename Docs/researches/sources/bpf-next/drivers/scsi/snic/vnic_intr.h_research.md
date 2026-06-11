# Research: sources/bpf-next/drivers/scsi/snic/vnic_intr.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_intr.h`
- Purpose: declares the SNIC/vNIC interrupt control register layout and the lightweight helpers that mask, unmask, and return interrupt credits to hardware.
- Important symbols: `struct vnic_intr_ctrl` maps MMIO registers; `struct vnic_intr` ties an index and `vnic_dev` to that MMIO block; `VNIC_INTR_TIMER_MAX`, `VNIC_INTR_TIMER_TYPE_ABS`, and `VNIC_INTR_TIMER_TYPE_QUIET` define configuration bounds and timer modes.
- Dependencies: uses PCI/MMIO helpers from `<linux/pci.h>` and the device abstraction from `vnic_dev.h`; inline functions rely on `iowrite32()` and `ioread32()`.
- Integration role: other SNIC queue/interrupt code can program coalescing and complete interrupts by returning credits via `int_credit_return`; the low 16 bits carry credit count and bits 16-17 request unmask/reset.
- Risks: helpers assume `intr->ctrl` is valid and mapped; credit count is truncated to 16 bits; no explicit memory barriers beyond MMIO ops.
- Study notes: `svnic_intr_return_all_credits()` shows the intended completion pattern: read hardware credits, return them all, unmask, reset timer.
