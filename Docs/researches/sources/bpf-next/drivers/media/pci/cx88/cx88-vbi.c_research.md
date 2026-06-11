# Research: sources/bpf-next/drivers/media/pci/cx88/cx88-vbi.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/cx88-vbi.c`
Purpose: VBI capture support for cx8800, including V4L2 VBI format reporting and vb2 DMA queue operations.

Important symbols/configuration: `cx8800_vbi_fmt()`; DMA controls `cx8800_start_vbi_dma()`, `cx8800_stop_vbi_dma()`, `cx8800_restart_vbi_queue()`; vb2 ops `queue_setup`, `buffer_prepare`, `buffer_finish`, `buffer_queue`, `start_streaming`, `stop_streaming`; exported `cx8800_vbi_qops`.

Dependencies: cx88 SRAM/RISC helpers, vb2 DMA-SG, V4L2 std flags, MMIO registers `MO_VBOS_CONTROL`, `MO_VBI_*`, `VID_CAPTURE_CONTROL`.

Integration role: used from `cx88-video.c` to expose `/dev/vbi*`, compute line counts per norm, allocate DMA programs, and stream VBI buffers alongside video using shared IRQ handling.

Risks: magic bits in `MO_VBOS_CONTROL`; stop path directly clears `MO_VID_DMACNTRL`/`VID_CAPTURE_CONTROL` before calling shared stop helper; assumptions about 525/625 line counts are fixed constants.

Study notes: VBI payload size is `line_count * 2048 * 2`; capture enable bits differ from normal video (`0x18` vs `0x06`).
