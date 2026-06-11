## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD DCN 3.2.0 ASIC definitions. It contains only C preprocessor constants, mapping 16-bit register fields to `__SHIFT` offsets and `_MASK` values for C20 PHY CR4 raw lanes.

Important symbol families visible here:

- `C20_PHY_CR4_RAWLANE1_DIG_FSM_*`: tail end of lane 1 RX calibration skip/status fields.
- `C20_PHY_CR4_RAWLANE2_DIG_*`: broad lane 2 coverage across TX/RX PCS, firmware transfer, PMA transfer, interrupt control, lane control, FSM control, scratch registers, calibration skip/fast-path controls, and RX calibration status.
- `C20_PHY_CR4_RAWLANE3_DIG_*`: beginning of the same lane-patterned definitions for lane 3, including TX/RX PCS, firmware transfer, PMA transfer, IRQ, and RX PCS context config fields.

Key configuration areas:

- Transfer handshakes: `RESET`, `REQ`, `ACK`, plus override-enable companions such as `RESET_OVRD_EN`, `REQ_OVRD_EN`, `ACK_OVRD_EN`.
- Lane/link controls: loopback enables, `LANE_LINK_NUM`, `LANE_NUMBER`, `CNTX_SEL`, `PSTATE`, `LPD`, `DATA_EN`, `INVERT`.
- TX context config: `RATE`, `WIDTH`, `MPLLB_SEL`, `VBOOST_EN`, `IBOOST_LVL`, `TERM_CTRL`, `DCC_*`, `TX_UNIQUE_ID`.
- RX context config: equalizer, CTLE, DFE, CDR, VCO, signal-detect, margining, adaptation, and termination fields.
- IRQ control: mask, enable, status, and clear fields for TX/RX rate, reset, request, loopback, retune, term control, lane mode, adaptation, and margining events.
- FSM/debug/control: jump address/bank, breakpoints, status monitor, firmware scratch registers, CR lock, fast power/calibration modes, and many `SKIP_*_CAL` fields.

Dependencies are not expressed in this chunk; it is a pure macro header. Its integration role is to provide hardware ABI constants used by lower-level AMD DRM/DCN register access code when composing, masking, or decoding MMIO/register values. The file is probably paired with register-address definitions elsewhere, but that is not visible here.

Risks are mostly hardware-definition risks: incorrect masks or shifts would silently program the wrong bits. The lane 2 and lane 3 blocks are highly repetitive, so copy/generated drift between lanes is a realistic maintenance hazard. Reserved-bit masks are explicitly present and should not be treated as writable feature fields. The chunk starts and ends mid-file, so no include guards, generator comments, or complete lane 3 coverage are visible.

Study notes: read each register block as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Override registers usually separate the desired override value from an `*_OVRD_EN` bit. IRQ fields often appear in status/clear pairs. Most registers are 16-bit-wide by convention in this chunk, with masks ending in `L`.
