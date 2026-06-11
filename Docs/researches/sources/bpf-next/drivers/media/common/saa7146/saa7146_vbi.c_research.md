# Research: sources/bpf-next/drivers/media/common/saa7146/saa7146_vbi.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_vbi.c`
- Purpose: VBI capture path for SAA7146, including a hardware workaround for buggy BRS acquisition, VB2 queue ops, DMA3/RPS1 setup, and IRQ completion.
- Important symbols: `vbi_workaround()` is the notable hardware workaround sequence; `saa7146_set_vbi_capture()` programs DMA3 and RPS1 for one VBI buffer; `vbi_begin()`/`vbi_stop()` manage capture lifetime; `vbi_qops` defines the VB2 contract.
- Dependencies: shared queue helpers from `saa7146_fops.c`, DMA page-table helpers, RPS macros/registers, `struct saa7146_vv`, and extension flags such as `SAA7146_USE_PORT_B_FOR_VBI`.
- Integration role: complements the regular video path with a separate DMA3-based VBI streaming pipeline registered by `saa7146_vv_init()`.
- Risks: PAL-centric constants are hard-coded (`1728`, line starts/counts); workaround behavior is explicitly underexplained and experimental; only one plane is exposed to userspace but an internal page table is placed in `buf->pt[2]`; stop paths must tear down timers and IRQ state carefully.
- Study notes: this file is strongly hardware-quirk driven; study `vbi_begin()` and `vbi_workaround()` before looking at queue ops.
