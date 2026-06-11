# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-vbi.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-vbi.c`
- Purpose: programs VBI task A/B capture and provides vb2 queue operations for VBI DMA.
- Important symbols/config: `VBI_LINE_COUNT`, `VBI_LINE_LENGTH`, `task_init()`, VBI-specific `buffer_activate()/buffer_prepare()/queue_setup()`, exported `saa7134_vbi_qops`, and `saa7134_irq_vbi_done()`.
- Dependencies: current `tvnorm` geometry, core pagetable/buffer helpers, vb2 DMA SG, scaler/VBI registers, and the shared timeout/IRQ infrastructure from the core.
- Integration role: core initializes `dev->vbi_q`, registers a VBI device node, and dispatches RA0 VBI interrupts here; buffers are finished only after both fields have been observed.
- Risks: `buffer_prepare()` rejects non-page-aligned SG offsets; visible line count is clamped to 17 and line length is fixed at 2048, so hardware or format variation is intentionally constrained; field tracking depends on reliable status bits.
- Study notes: this path is simpler than video capture because it always programs both task A and B for VBI and maps DMA channels 2 and 3 to the same pagetable-backed buffer halves.
