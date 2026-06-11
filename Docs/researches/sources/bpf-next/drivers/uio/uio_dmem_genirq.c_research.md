# Research: sources/bpf-next/drivers/uio/uio_dmem_genirq.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/uio/uio_dmem_genirq.c`
- Purpose: generic platform UIO driver that combines fixed MMIO regions with dynamic DMA-coherent regions allocated on first open, plus generic IRQ masking/unmasking.
- Important symbols/config: `struct uio_dmem_genirq_platdata`; open/release allocate/free `UIO_MEM_DMA_COHERENT` regions; `uio_dmem_genirq_handler()` disables IRQ in the controller and leaves hardware ack to userspace.
- Dependencies: platform devices, runtime PM, DMA coherent allocation, IRQ APIs, optional DT instantiation, and platform data `struct uio_dmem_genirq_pdata`.
- Integration role: exposes a reusable userspace-driver shell for simple devices that need dynamic buffers as well as MMIO; runtime PM is tied to open/close reference count.
- Risks: device drivers/userspace must coordinate hardware-level interrupt ack correctly; dynamic regions consume slots from `MAX_UIO_MAPS`; open/close allocation logic depends on refcount and `DMEM_MAP_ERROR` sentinel handling.
- Study notes: key pieces are probe-time region enumeration and the first-open/last-close DMA buffer lifecycle.
