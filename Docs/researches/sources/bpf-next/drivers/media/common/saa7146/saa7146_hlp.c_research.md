# Research: sources/bpf-next/drivers/media/common/saa7146/saa7146_hlp.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_hlp.c`
- Purpose: low-level capture-engine programming helpers for scaling, output format, DMA register programming, and RPS script generation.
- Important symbols: `calculate_h_scale_registers()` and `calculate_v_scale_registers()` encode the chip’s scaler math/tables; `saa7146_write_out_dma()` pushes a `saa7146_video_dma` descriptor into DMA registers; `saa7146_set_capture()` computes window/format/DMA setup and launches RPS0 capture.
- Dependencies: `saa7146_vv` state (standard, flips, current source/sync), register macros, format metadata from `saa7146_video.c`, and hardware-specific coefficient tables embedded in this file.
- Integration role: this is the hardware programming backend invoked when a queued video buffer becomes active.
- Risks: many “fixme” comments around alternate fields, bytesperline for planar formats, and vflip interactions; scaling formulas are hardware-specific and opaque; planar capture assumes page-table layout conventions established elsewhere.
- Study notes: focus on call chain `saa7146_set_capture()` -> format/scaler helpers -> DMA programming -> `program_capture_engine()`; the coefficient tables are implementation data, not policy.
