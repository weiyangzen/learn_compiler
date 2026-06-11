# Research: sources/bpf-next/drivers/media/platform/nxp/imx-pxp.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx-pxp.c`

- Purpose: V4L2 mem2mem driver for the i.MX PXP block, exposing scaling, colorspace conversion, rotation, and flips through a `/dev/video*` mem2mem node.
- Important symbols: `formats[]` is the pixel-format capability table; `struct pxp_ctx` carries per-file state; `pxp_setup_csc()` selects hardcoded CSC matrices from source/destination colorimetry; `pxp_start()` programs the whole job into hardware; `pxp_imx6ull_data_path_ctrl0()` and `pxp_imx7d_data_path_ctrl0()` encode SoC-specific mux topology.
- Dependencies: Linux V4L2 mem2mem core, videobuf2 DMA-contig, regmap/MMIO, clock and IRQ infrastructure, and the register/bit definitions from `imx-pxp.h`.
- Integration role: bridges V4L2 ioctls/controls (`HFLIP`, `VFLIP`, `ROTATE`, `ALPHA_COMPONENT`) to PXP registers, handles job scheduling through `v4l2_m2m_*`, and binds as a platform driver for `fsl,imx6ull-pxp` / `fsl,imx7d-pxp`.
- Risks: `pxp_device_run()` ignores the return value of `pxp_start()`, so DMA-address acquisition failure can leave the mem2mem job flow inconsistent; `pxp_job_abort()` only sets `ctx->aborting`, but no visible path checks it, so abort handling appears incomplete in this file; default context setup initializes `colorspace` but not the rest of colorimetry fields until formats are set.
- Study notes: format handling is asymmetric by design (`MEM2MEM_OUTPUT` vs `MEM2MEM_CAPTURE` flags); CSC is only applied for YUV<->RGB conversions, not for YUV-to-YUV re-encoding between different matrices/ranges; scaling logic has special handling for chroma-subsampled formats to avoid sampling past the right edge.
