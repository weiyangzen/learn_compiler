# Research: sources/bpf-next/drivers/media/common/saa7146/saa7146_core.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_core.c`
- Purpose: generic PCI core for SAA7146 devices: probe/remove, IRQ dispatch, DEBI wait helpers, GPIO, DMA page-table helpers, and extension registration.
- Important symbols: `saa7146_init_one()`/`saa7146_remove_one()` manage PCI lifecycle; `interrupt_hw()` demultiplexes extension, video/VBI, and I2C interrupts; `saa7146_vmalloc_build_pgtable()` and friends create DMA page tables; `saa7146_register_extension()` exposes the extension model.
- Dependencies: PCI, DMA-coherent APIs, `media/drv-intf/saa7146.h`, and extension callbacks (`probe`, `attach`, `detach`, `irq_func`).
- Integration role: base layer used by board-specific SAA7146 drivers; exports helpers for video, I2C, and extension modules to share one hardware abstraction.
- Risks: probe path has many staged allocations and cleanup labels; extension callbacks are trusted heavily; IRQ handler disables unexpected interrupt sources permanently; `sprintf(dev->name, ...)` assumes buffer sizing in the struct definition.
- Study notes: the extension architecture is central: generic core owns PCI/IRQ/DMA, while per-board modules plug behavior through `struct saa7146_extension`.
