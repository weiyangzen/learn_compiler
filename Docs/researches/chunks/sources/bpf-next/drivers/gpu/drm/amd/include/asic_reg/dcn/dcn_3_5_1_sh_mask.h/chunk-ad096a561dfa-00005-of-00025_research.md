## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register shift/mask header. It contains no executable logic, only `#define` constants describing bit positions and masks for MMIO register fields. The visible portion starts mid-definition around `DISP_INTERRUPT_STATUS_CONTINUE19` and ends mid-`DC_PERFMON4` definitions, so include guards, comments, and earlier/later register groups are not visible.

Important symbol families:

- `DISP_INTERRUPT_STATUS_CONTINUE20` through `CONTINUE25`: packed display interrupt status bits, including OTG CPU/VUPDATE/GSL/VSTARTUP/VREADY, I2C/DDC, DP fast-training and stream-disable, DCPG power, DSC perfmon, DMCUB mailbox/timer/data interrupts, DPIA, HPO, and MMHUBBUB warmup.
- `*_INTERRUPT_DEST`: interrupt routing/destination masks for DCCG, DMU/DMCUB, DCPG, MMHUBBUB, WB, DCHUB/HUBP, DPP, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO, AZ audio, AUX, DSC, and HPO.
- `DC_GPU_TIMER_START_POSITION_*`: per-pipe start-position fields for VREADY, FLIP, V_UPDATE_NO_LOCK, and FLIP_AWAY events.
- `DMCUB_*`: DMCUB security, RBBMIF timeout/status, memory-region windows, interrupt enable/ack/status/type, external interrupt status/ack, fault addresses, inbox/outbox rings, scratch registers, control, GPINT data, memory power, and processor ID.
- `MCIF_WB_*`, `MMHUBBUB_*`, `WBIF0_*`: writeback buffer manager control/status, buffer addresses and resolution, QoS/watermark/security, warmup engine, memory power, clock/reset, and outstanding counter fields.
- `DC_PERFMON3_*` and beginning of `DC_PERFMON4_*`: perf counter selection, state, counter values, interrupt status/ack, run-enable control, and read selection.

Dependencies are implicit: these macros are consumed by AMDGPU/DC register-access helpers and display driver code that combines register base addresses with field masks/shifts. The header itself has no visible includes, types, functions, or local dependencies in this chunk.

Integration role: this file is part of the hardware ABI between the kernel display driver and DCN 3.5.1 registers. Correct values are required for interrupt handling, mailbox communication with DMCUB firmware, display timing events, writeback buffer management, power/security programming, and performance monitoring.

Risks and gotchas:

- Values must exactly match hardware docs; a one-bit error can route/ack the wrong interrupt or corrupt register programming.
- Several names are intentionally mechanical and easy to misuse, especially `*_MASK_MASK` fields and repeated per-instance patterns.
- Visible typo-like names such as `INTERRPUT` are likely generated ABI names and should not be “fixed” casually if referenced elsewhere.
- `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK__SHIFT` appears duplicated in the chunk.
- Masks use `L` suffix constants; callers should preserve expected register width semantics.
- Because this is a partial chunk, absence of a field/register cannot be treated as absence from the full file.

Study notes: read names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Many registers reserve bit `31` as a continuation/status-chain marker. Per-engine groups follow predictable numbering, so comparing OTG/HUBP/DPP/DSC instances is useful for spotting generation errors or unsupported instance counts.
