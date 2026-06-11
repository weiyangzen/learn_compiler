## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated AMDGPU ASIC register bitfield header for DPCS 4.2.2. It contains only preprocessor constants, mostly paired `__SHIFT` and `_MASK` definitions for 16-bit hardware registers. The visible range covers the end of `RAWLANE3` PCS/PMA/FSM/IRQ/TX/RX control fields, then starts repeated `RAWAONLANE0`, `RAWAONLANE1`, and part of `RAWAONLANE2` always-on lane analog/adaptation fields.

Important symbol families:
- `DPCSSYS_CR4_RAWLANE3_DIG_PCS_XF_*`: PCS cross-fabric TX/RX override, input, output, ATE, adaptation, lane number, term control, loopback, and RX equalization fields.
- `DPCSSYS_CR4_RAWLANE3_DIG_FSM_*`: finite-state-machine override/control and monitor fields, fast calibration/adaptation flags, common calibration status, DCC status, lock bits, and OCLA enables.
- `DPCSSYS_CR4_RAWLANE3_DIG_IRQ_CTL_*`: per-event IRQ status, clear, and mask bits for RX/TX reset/request, rate, pstate, adaptation, lane transceiver mode, phase calibration, loopback, and DCC on-demand.
- `DPCSSYS_CR4_RAWLANE3_DIG_PMA_XF_*`: PMA-facing lane/supervisor/TX/RX override paths, MPLL state enables, PMA data enables, RTUNE, MPHY PWM/async controls, and RX adaptation phase adjustment.
- `DPCSSYS_CR4_RAWLANE3_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM enable, clock select, RX LOS masking, data-enable override counters, continuous calibration/adaptation status, and OCLA visibility controls.
- `DPCSSYS_CR4_RAWAONLANE{0,1,2}_DIG_*`: repeated always-on lane fields for AFE/DFE offsets, RX adaptation values, slicer controls, MPLL coarse tuning/disable/status, fast flags, TX/RX disable overrides, signal detect filtering/calibration, DCC calibration codes, firmware config words, and lane transceiver mode.

Dependencies are implicit: this file is meant to be included by AMDGPU display/PHY driver code that already knows register addresses and uses these masks/shifts to compose MMIO values. The constants do not include accessors, types, or runtime logic. Integration likely relies on companion address headers and common AMD register macros that combine a register address with these field masks.

Risks:
- The chunk starts and ends mid-file, with one leading truncated macro fragment and a final incomplete `RAWAONLANE2_DIG_RX_OVRD_OUT_1` definition, so the visible text is not independently compilable.
- These definitions encode hardware ABI. Any typo in a mask, shift, lane number, or reserved-field range can cause incorrect MMIO writes.
- Many visible fields are override enables for reset, request, clock, adaptation, signal detect, term control, loopback, PMA data enable, and calibration. Misuse can disturb PHY bring-up or link training.
- Reserved masks are exposed but should generally be preserved/avoided by caller code unless hardware documentation says otherwise.
- Lane blocks are highly repetitive; copy/paste or generated-header drift between lanes can be hard to spot manually.

Study notes: read names structurally as `BLOCK__FIELD__SHIFT` and `BLOCK__FIELD_MASK`. Multi-bit masks show field width, while matching shift gives the insertion/extraction offset. The `RAWLANE3` area is mainly live PCS/PMA control and status; the `RAWAONLANE*` area is mostly analog always-on calibration/adaptation state. For driver work, use these constants through established register helper macros rather than hand-rolled bit arithmetic.
