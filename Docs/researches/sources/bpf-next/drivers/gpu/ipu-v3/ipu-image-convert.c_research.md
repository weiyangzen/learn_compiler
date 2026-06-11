# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-image-convert.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-image-convert.c`
- High-level queued image conversion engine built on IC + IDMAC. It validates formats, splits oversized jobs into seam-aware tiles, supports optional 90-degree rotation via the IRT and intermediate DMA buffers, queues async runs, and completes work from EOF IRQs.
- Important interfaces are `ipu_image_convert_adjust()`, `ipu_image_convert_verify()`, `ipu_image_convert_prepare()`, `ipu_image_convert_queue()`, `ipu_image_convert_abort()`, and `ipu_image_convert_unprepare()`. Internally, `calc_image_resize_coefficients()`, `find_seams()`, `calc_tile_resize_coefficients()`, `convert_start()`, and `eof_irq()` are the core scheduling/math pieces.
- This file is the strongest integrator in the subset, depending on CPMEM, IC, CSC, IDMAC, IRQ mapping, DMA allocation, and rotation helpers. Risks/study notes: state management is complex and concurrency-heavy; double-buffering is explicitly disabled for planar formats or per-tile-varying jobs because shared CPMEM UV offsets and coefficients cannot vary per buffer; abort may wait up to 10 seconds before force-stopping hardware.
