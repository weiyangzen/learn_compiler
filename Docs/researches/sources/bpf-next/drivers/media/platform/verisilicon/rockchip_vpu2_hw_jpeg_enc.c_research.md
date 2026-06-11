# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_jpeg_enc.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_jpeg_enc.c`
Purpose: drives the Rockchip VEPU2 JPEG baseline encoder for one shot and reports produced payload size on completion.

Important symbols/configuration: `rockchip_vpu2_set_src_img_ctrl()` configures row length, right/bottom overfill cropping, and input pixel format. `rockchip_vpu2_jpeg_enc_set_buffers()` programs output stream address/limit and 1/2/3-plane input addresses. `rockchip_vpu2_jpeg_enc_set_qtable()` writes luma then chroma quant tables in hardware-specific order; the comment explicitly warns the two contiguous loops must stay separate. `rockchip_vpu2_jpeg_enc_run()` assembles the JPEG header in software via `hantro_jpeg_header_assemble()`, writes encoder mode/endian/burst settings, then starts hardware. `rockchip_vpu2_jpeg_enc_done()` derives bytes used from `VEPU_REG_STR_BUF_LIMIT`.

Dependencies/integration: uses `hantro_jpeg_ctx`, `ctx->vpu_dst_fmt->header_size`, VB2 DMA/VADDR helpers, and register definitions from `rockchip_vpu2_regs.h`. Wired up as JPEG encode ops in `rockchip_vpu_hw.c`.

Risks/study notes: output buffer accounting assumes the header is prewritten and hardware only fills entropy-coded data after it. Plane count >3 is only guarded by `WARN_ON`. `bytesused` comes from a register divided by 8, so the unit contract with hardware matters.
