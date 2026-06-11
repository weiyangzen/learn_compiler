## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for display-engine MMIO registers, grouped by `addressBlock` comments. There is no executable logic here; its purpose is to let driver code compose, extract, and update hardware register fields consistently.

Important visible register groups include:

- `DC_PERFMON2_*` and `DC_PERFMON3_*`: performance monitor counter control, state, count-off interrupt, counter value, high/low readout fields.
- `DC_GPU_TIMER_*`: GPU timer read controls and start-position fields for `V_UPDATE`, `VSTARTUP`, `VREADY`, `FLIP`, `FLIP_AWAY`, and no-lock variants.
- `*_INTERRUPT_DEST`: interrupt destination routing masks for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO, DCIO, AZ audio, AUX, DSC, and HPO.
- `DMU_*`, `DMCUB_*`: display microcontroller and DMCUB control fields, including clocks, memory power, security/fault controls, mailbox/inbox/outbox registers, scratch registers, GPINT data, timers, and soft reset.
- `DOMAIN*_PG_*` and `DC_IP_REQUEST_CNTL`: power-gating configuration/status for visible domains.
- `DWB_*`: display writeback top/control fields, frame capture, CRC, output format, overflow status/counters, color/gamut remap, OGAM LUT and piecewise-linear region programming.

The file depends only on the C preprocessor. Consumers are expected to include it alongside matching register-offset headers and use the macros with AMDGPU/DC register access helpers. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is compatible with common read-modify-write helper patterns.

Integration role: this header is ABI-adjacent hardware description data for the AMD DRM display driver. Correctness depends on exact agreement with the DCN 3.1.5 hardware register specification. The macros are likely used throughout low-level display, interrupt, power, microcontroller, perfmon, and writeback programming paths.

Risks and caveats:

- This chunk begins and ends mid-file, including a truncated opening symbol and an incomplete final `DC_PERFMON3_PERFMON_CNTL2__PERFMON_CNTOFF_INT_TYPE__SHIFT` line, so the visible text alone is not self-contained.
- A wrong mask or shift can silently corrupt unrelated register bits during MMIO programming.
- Many register layouts are repetitive but not identical; copy/paste or generated-data errors are easy to miss.
- Several masks use high bits such as `0x80000000L`; signedness-sensitive code should treat register values as unsigned-width data.
- Interrupt destination fields are one-bit routing selectors in dense bitmaps; mixing up instance numbering such as `HUBP`, `OTG`, `AUX`, `DSC`, or `DWB` would route or acknowledge the wrong hardware event.

Study notes: read this as a hardware schema, not ordinary C logic. Track each `addressBlock` boundary, then map fields by subsystem: perf counters, interrupt routing, DMU/DMCUB control, power gating, and DWB/color processing. When debugging users of these macros, verify both the register offset source and this mask/shift header match the same ASIC generation.
