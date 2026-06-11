## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.0 register bitfield mask/shift header. It contains only C preprocessor constants, mapping display/audio/power/interrupt hardware register fields to `__SHIFT` and `_MASK` values. There are no functions, structs, control flow, or runtime logic visible.

Important symbol patterns:
- `REGISTER__FIELD__SHIFT` gives the bit offset.
- `REGISTER__FIELD_MASK` gives the field mask, mostly 32-bit hex literals with `L`.
- Full-register fields use `0xFFFFFFFFL`, for example DTO phase/modulo, latch values, LPIB, and descriptor data.
- Repeated per-instance blocks exist for OTG/DTO, DPPCLK, DC perfmon, power domains, HUBP/DPP interrupts, and Azalia codec endpoints.

Major visible register groups:
- Display clock/control: `OTG*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, `DPPCLK*_DTO_PARAM`, `DENTIST_DISPCLK_CNTL`, `DCCG_SOFT_RESET`.
- Symbol/HDMI clocks: `SYMCLK*_CLOCK_ENABLE`, `FORCE_SYMCLK_DISABLE`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `HDMISTREAMCLK0_DTO_PARAM`.
- Audio/Azalia codec: many `AZALIA_F2_*` fields covering codec root parameters, converter format, channel/stream IDs, pin control, speaker/channel allocation, HBR, LPIB snapshots, format-change status, IEC 60958 channel-status overrides, and input converter/pin paths.
- Performance monitoring: `DC_PERFMON0/1/2_*` counter control, state, interrupt/status/ack, high/low counter reads.
- Power/domain control: `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS*`, `DCPG_INTERRUPT_CONTROL_1`.
- Interrupt fan-out: `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE19` expose chained display interrupt status registers for OTG, DIG, HPD, AUX, WBSCL, DCCG, DMU, DIO, DPP, HUBP, MPC, OPP, MMHUBBUB, DCIO, DCPG, and Azalia events.
- Misc DC/DMU/Z-state/GPU timer: `DC_IP_REQUEST_CNTL`, `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_*`, `DC_GPU_TIMER_*`.

Dependencies and integration role:
- This header is intended to be included by AMDGPU DC register access code that combines register offsets from related ASIC headers with these masks/shifts.
- It is hardware ABI data: correctness depends on exact alignment with DCN 3.5.0 silicon/register specs.
- Consumers likely use these macros with read/modify/write helpers to extract or program register fields.

Risks:
- A wrong shift or mask silently programs the wrong hardware bits.
- Some fields intentionally alias the same bit for status and clear semantics, for example interrupt and interrupt-clear macros sharing shifts/masks; consumers must know write-one-to-clear behavior from register semantics.
- The chunk starts and ends mid-file, so nearby include guards, address definitions, generated metadata, and the rest of `DISP_INTERRUPT_STATUS_CONTINUE19` are not visible.
- Repeated indexed blocks invite copy/paste mistakes; instance numbers, DIG/OTG/HPD/AUX naming, and bit positions should be checked carefully when editing.

Study notes:
- Treat this file as data, not logic.
- Do not hand-edit unless updating from authoritative register generation/spec output.
- When tracing a field, search for the register prefix and then pair the `__SHIFT` and `_MASK` definitions together.
- Pay attention to chained interrupt continuation bits such as `DISP_INTERRUPT_STATUS_CONTINUE*_MASK`; they indicate more status registers must be inspected.
