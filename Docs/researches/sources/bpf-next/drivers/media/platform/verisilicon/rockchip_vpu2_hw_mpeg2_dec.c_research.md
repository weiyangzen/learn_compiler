# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_mpeg2_dec.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_mpeg2_dec.c`
Purpose: configures VDPU2 for stateless MPEG-2 slice decoding.

Important symbols/configuration: register macros cover decoder mode 5 and MPEG-2-specific picture/fcode fields. `rockchip_vpu2_mpeg2_dec_set_quantisation()` copies the V4L2 quantization matrices into a DMA buffer and points hardware at it. `rockchip_vpu2_mpeg2_dec_set_buffers()` resolves forward/backward references from timestamps, handles frame vs top/bottom field addressing, and writes current/ref buffer base registers. `rockchip_vpu2_mpeg2_dec_run()` programs generic decode setup, MPEG-2 picture flags, motion vector codes, qtable, buffers, then sets `DEC_E`.

Dependencies/integration: relies on V4L2 stateless MPEG-2 controls, `hantro_get_ref()`, `hantro_mpeg2_dec_copy_qtable()`, and VB2 DMA helpers. Exported through Rockchip VDPU2 codec-op tables.

Risks/study notes: field-picture reference selection logic is dense and easy to regress. When a forward/backward ref is absent it falls back to the current frame buffer, which is a hardware compatibility choice worth preserving. Endianness differs from the H.264 path (`DEC_IN_ENDIAN(1)` here).
