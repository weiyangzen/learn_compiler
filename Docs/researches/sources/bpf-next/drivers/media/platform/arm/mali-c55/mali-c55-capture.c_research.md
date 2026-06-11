# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-capture.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-capture.c`
Implements the V4L2 capture video nodes for full-resolution and optional downscale outputs, including format tables, link validation, vb2 queueing, register programming for writers, and stream start/stop. Important symbols are `mali_c55_fmts`, `mali_c55_link_validate()`, `mali_c55_set_next_buffer()`, `mali_c55_set_plane_done()`, `mali_c55_try_fmt()`, and `mali_c55_register_capture_devs()`. It depends on the register map, shared device structs, resizer subdevices, media graph validation, vb2 DMA-contig, and runtime PM. Risks/study notes: GREY output is an intentional NV12M hack, stride alignment to 16 bytes is based on experiment not docs, output underflow disables frame writes rather than stalling, and multipane completion depends on paired IRQ ordering plus the `planes_pending` counter.
