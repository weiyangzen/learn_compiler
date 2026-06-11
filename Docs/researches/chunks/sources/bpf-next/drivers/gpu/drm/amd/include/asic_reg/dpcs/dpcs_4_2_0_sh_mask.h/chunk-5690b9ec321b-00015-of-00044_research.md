## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a partial view of an AMDGPU DRM ASIC register shift/mask header for DPCS 4.2.0. It contains only C preprocessor `#define`s mapping hardware register bitfields to `__SHIFT` and `_MASK` constants. The visible region is mostly for `DPCSSYS_CR1_RAWLANE0`, `RAWLANE1`, and beginning of `RAWLANE2` digital PCS/PMA/FSM/IRQ control fields.

Important symbol groups:
- `DPCSSYS_CR1_RAWLANE*_DIG_PCS_XF_*`: PCS cross-interface override/status fields for TX/RX, ATE overrides, loopback enables, lane number, RX equalization, adaptation feedback, term control, and phase-2 calibration.
- `DPCSSYS_CR1_RAWLANE*_DIG_FSM_*`: FSM override, status, fast calibration/adaptation flags, common calibration status, CR lock, DCC flags/status, OCLA, and RX IQ phase offset.
- `DPCSSYS_CR1_RAWLANE*_DIG_IRQ_CTL_*`: IRQ status, clear, and mask fields for RX/TX reset/request/rate/pstate/adaptation, lane transceiver mode, RX phase-2 calibration, loopback, and DCC on-demand IRQ.
- `DPCSSYS_CR1_RAWLANE*_DIG_PMA_XF_*`: PMA interface overrides and acknowledgements for lane/MPLL state, TX/RX request/reset/data enables, RTUNE, MPHY PWM/async controls, and RX adaptation map override.
- `DPCSSYS_CR1_RAWLANE*_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM, clock, DCC/adaptation/offcan status, LOS mask count, data-enable override timing, and OCLA controls.

The file has no functions, types, includes, or runtime logic in the visible chunk. Its dependency model is macro-only: driver code can include it and combine these constants with register addresses from companion ASIC register headers. The values are low 16-bit masks with `L` suffixes, and each field follows a consistent generated naming convention: `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.

Integration role is hardware ABI-adjacent: these constants define how software packs/unpacks bitfields for AMD DisplayPort/PHY-related hardware registers. Any mismatch between these values and silicon documentation would directly affect MMIO programming, lane bring-up, calibration, interrupt masking/clearing, or diagnostics.

Risks and cautions:
- The chunk starts mid-definition (`X_RXDET_MASK`) and ends mid-token (`//DPCSSYS_CR1_RAWLANE2_`), so file guards, includes, earlier register groups, and later lane-2/lane-3 definitions are not visible.
- Many lane groups are repeated with only lane index changes; copy/generated drift would be hard to spot manually.
- Reserved masks are explicitly defined and should not be treated as writable feature bits.
- Several override-enable/value pairs are adjacent; callers must set both the value and enable fields correctly.
- IRQ status and IRQ clear fields have separate macros; confusing them could leave interrupts uncleared or mask the wrong source.

Study notes: read this as a generated register schema, not hand-written logic. The key task is correlating a register block name, lane number, field name, shift, and mask, then checking how caller code applies `REG_SET_FIELD`-style helpers or manual bit operations against these constants.
