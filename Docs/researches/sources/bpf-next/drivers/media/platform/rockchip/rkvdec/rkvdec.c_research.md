# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.c`
- Purpose: core Rockchip decoder driver covering format negotiation, V4L2 mem2mem plumbing, request/control setup, buffer lifecycle, runtime PM, watchdog/IRQ handling, SoC variant selection, and probe/remove.
- Important symbols/configuration: `rkvdec_*_ctrl_descs` and `*_coded_fmts[]` tables define per-codec controls/formats; `rkvdec_fill_decoded_pixfmt()` appends per-variant COLMV storage; `rkvdec_start_streaming()` allocates RCBs before backend `start()`; variant tables at the bottom bind SoC compatibles to ops, RCB size tables, and matrix-flattening rules.
- Dependencies/integration: backends plug in through `struct rkvdec_coded_fmt_ops`; V4L2 mem2mem, vb2 DMA-contig, runtime PM, IOMMU, genalloc SRAM pools, and clock APIs are all part of the core flow.
- Risks/study notes: multicore hardware is intentionally suppressed to one exposed instance (`rkvdec_disable_multicore()`), so scaling beyond one core is a known missing feature; IRQ/watchdog paths differ by variant and are a good place to study failure handling, especially IOMMU reset/restore behavior and the split between `regs` vs. `link` MMIO regions.
