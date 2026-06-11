## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 2.0 display hardware. It exposes `__SHIFT` and `__MASK` macros for programming MMIO registers, mainly around interrupt status/routing, writeback (`WB`), writeback scaler (`WBSCL`), performance monitoring, and MCIF/MMHUBBUB buffer-manager blocks. No logic appears here; the file is a symbol table for other driver code.

Important visible symbol groups:
- `DISP_INTERRUPT_STATUS_CONTINUE22/23/24`: status bits for DCPG power up/down events, ABM readiness/update, OTG `V_UPDATE_NO_LOCK`, DSC underflow/core error/perfmon events, and DMCUB timer/inbox/outbox/fault interrupts.
- `*_INTERRUPT_DEST` families: routing/enable-style bitfields for DCCG, DMU/DMCUB, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG0-5, DIG, I2C/DDC/HPD, DCIO, HPD, AZ audio, AUX, and DSC blocks. These define which interrupt destinations are asserted for each hardware event.
- `WB_*` and `CNV_*`: writeback enable, clock/power gating, capture mode, crop window, update lock/pending state, CRC/test/debug, warm-up, and soft reset controls.
- `WBSCL_*`: coefficient RAM programming, tap counts, scaling ratios/init values, rounding/clamp/outside-pixel policy, overflow/conflict status, CRC/debug, and backpressure counters.
- `DC_PERFMON3_*`: perf counter event selection, control/state, counter-off interrupt handling, and high/low value reads.
- `MCIF_WB0_*` and `MCIF_WB1_*`: writeback buffer manager control/status, per-buffer address/offset/high bits, pitch, resolution, VCE lock/interrupt control, NB P-state and watermarking, QoS, security level, and arbitration.
- `WBIF0_*` / `MMHUBBUB_*`: writeback interface timeout/watermark/outstanding counters plus MMHUBBUB memory power and clock controls.

Dependencies and integration role:
- The naming scheme implies these macros pair with separate register-address headers and shared register access helpers elsewhere in the AMD DRM DCN stack.
- `addressBlock:` comments segment the file by hardware IP block, which is how driver code likely maps them to per-block programming routines.
- Repeated banks (`OTG0`..`OTG5`, `MCIF_WB0`/`1`, `DSC0`..`5`) show this header supports multi-instance hardware blocks through duplicated bit definitions rather than abstractions.

Risks and sharp edges visible in the chunk:
- This is highly repetitive, so silent generation/copy errors are hard to spot by inspection; the chunk even begins mid-token, confirming this is only a partial view.
- The API is entirely macro-based, with no type safety; callers must combine shifts/masks correctly and avoid mixing similarly named banks or status/destination registers.
- Several registers encode lock/ack/pending semantics (`CNV_UPDATE`, overflow/conflict status, VCE/SW interrupt ack bits); misuse can cause lost interrupts or stuck update state.
- Address handling for MCIF buffers is split across low/high registers plus offsets, which is error-prone for 40-bit-style physical addresses and per-plane Y/C layout.
- Power, clock-gate, self-refresh, watermark, and NB P-state controls are coupled to runtime behavior; incorrect programming can create underrun/overflow or latency regressions.

Study notes:
- Read this file by `addressBlock` rather than linearly; each block corresponds to a hardware unit.
- The key convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; this is enough to reconstruct bitfield encodings mechanically.
- For follow-up research, the most useful companions would be the corresponding offset header and the DCN 2.0 driver code that writes these registers, especially for `WB`, `WBSCL`, `MCIF_WB*`, and interrupt-routing setup.
