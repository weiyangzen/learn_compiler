# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gmr.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gmr.c`
- Purpose: binds/unbinds guest memory regions (GMR2) by emitting FIFO commands that define a GMR and remap its page list into SVGA-visible guest memory.
- Important symbols/configuration: `VMW_PPN_PER_REMAP` caps pages per remap command; `vmw_gmr2_bind()` computes a single reserved FIFO region containing one `SVGA_CMD_DEFINE_GMR2` plus one or more `SVGA_CMD_REMAP_GMR2` blocks; remap flags switch between 32-bit and 64-bit PPN encoding based on `VMW_PPN_SIZE`.
- Dependencies: FIFO reserve/commit macros, `vmw_piter` scatter-gather iterator helpers, device capability `SVGA_CAP_GMR2`, and SVGAFifo command structs.
- Integration role: low-level memory aperture programming for BO placement in GMR space. Other BO/resource code can request GMR backing, and this file is the hardware-facing binder.
- Risks: command-size calculation must exactly match emitted words (`BUG_ON(cmd != cmd_orig + cmd_size / sizeof(*cmd))` guards this); only GMR2 is supported here, so capability mismatch hard-fails; no fallback path if FIFO reserve fails except `-ENOMEM`.
- Study notes: read `vmw_gmr_bind()` first: it is mostly a thin capability/iterator wrapper around `vmw_gmr2_bind()`. The unbind path simply redefines the GMR with `numPages = 0`.
