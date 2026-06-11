# Research: sources/bpf-next/drivers/media/platform/verisilicon/stm32mp25_vpu_hw.c

Source group: `group-002226-cd5779fdcb3d`
Grouped report: `Docs/researches/groups/group-002226-cd5779fdcb3d_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/stm32mp25_vpu_hw.c`
Purpose: STM32MP25 platform wiring for separate VDEC and VENC Hantro blocks.

Important symbols/configuration: `stm32mp25_vdec_fmts` exposes NV12 plus VP8/H.264 decode; `stm32mp25_venc_fmts` exposes common raw YUV inputs and JPEG output up to 4K. `stm32mp25_venc_irq()` handles H1 encoder interrupts by acknowledging only `H1_REG_INTERRUPT_BIT`. `stm32mp25_venc_reset()` uses `reset_control_reset(vpu->resets)` instead of register-level soft reset. Codec-op tables bind decode to generic G1 helpers and encode to generic H1 JPEG helpers. Two separate `hantro_variant` objects model decoder vs encoder devices.

Dependencies/integration: uses Hantro core, H1 register definitions, and reset-controller infrastructure. Consumed as platform variant metadata.

Risks/study notes: unlike Rockchip files, this one splits decode and encode into separate variants/devices. There is no MPEG-2 support exposed. Reset behavior depends entirely on external reset lines.
