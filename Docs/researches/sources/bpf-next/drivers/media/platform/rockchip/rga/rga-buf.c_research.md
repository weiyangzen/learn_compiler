# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/rga-buf.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga-buf.c`
vb2 queue/buffer implementation for RGA: it sizes queues from `rga_frame.pix`, allocates a per-buffer coherent descriptor table, fills MMU descriptors from SG DMA pages, computes planar offsets, and handles runtime-PM stream start/stop. Major visible risks are an off-by-one bound check in `fill_descriptors()` (`>` instead of `>=`), and fallback plane offsets computed from `width * height` rather than stride-aware layout, which is easy to get wrong for padded formats.
