## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU ASIC register bitfield header. It defines `#define` constants for DPCS 4.2.0 register fields, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is purely preprocessor data: no functions, types, includes, tests, or build logic appear in this partial view.

Important visible register families:

- `DPCSSYS_CR1_RAWLANE2_*` and `DPCSSYS_CR1_RAWLANE3_*`: per-raw-lane digital PCS/PMA/FSM/IRQ controls.
- `DPCSSYS_CR1_RAWAONLANE0_*` and partial `RAWAONLANE1_*`: always-on lane analog/adaptation/calibration controls.
- IRQ fields cover RX/TX reset/request, rate, pstate, adaptation request/disable, lane transceiver mode, phase-2 calibration, loopback, and DCC-on-demand interrupt status/clear/mask bits.
- PMA/PCS override fields expose TX/RX request/reset, data enable, async/beacon, loopback, MPLL state, ATE override, rate/width/pstate/LPD, VCO/ref load values, and RX equalization/adaptation controls.
- FSM fields expose override control, memory address/status monitoring, fast calibration/adaptation flags, common calibration status, DCC flags/status, lock bits, and OCLA enables.
- AON lane fields expose RX adaptation measurements/settings such as IQ, FOM, ATT/VGA/CTLE/DFE taps, phase adjust, slicer control, signal detect, VREF, DCC calibration codes, MPLL disable/status, firmware config, and TX/RX disable overrides.

Dependencies are implicit: this header is meant to be included by AMD DRM register programming code together with matching register-address definitions. Consumers would combine these masks/shifts with read-modify-write helpers or generated register access macros. The `L` suffix on masks makes constants long integer literals, consistent with low-level C register bit operations.

Integration role: this file is ABI/hardware-interface relevant. It maps symbolic field names to exact bit positions and masks for DPCS registers; driver code can avoid hard-coded numeric bitfields when programming DisplayPort/PHY lane state, calibration, interrupts, and diagnostics.

Risks and caveats:

- The chunk starts and ends mid-file; the first visible line appears truncated, and the final `RAWAONLANE1_DIG_RX_OVRD_OUT_3` block is incomplete.
- Many definitions are repeated per lane with only lane number changes; copy-generation errors would be hard to spot manually.
- Reserved masks are present and should be respected during read-modify-write operations.
- Field widths vary from 1 bit to full 16-bit masks; callers must shift values before masking and avoid overflowing field widths.
- Some names look hardware-generated or misspelled, such as `TRESH` and `SIGDEF`; these should not be “corrected” without checking the generator/spec because downstream code may depend on exact names.

Study notes: treat this as hardware contract data, not logic. The useful way to read it is by register family: IRQ handling, PMA/PCS overrides, FSM/calibration controls, then always-on analog/adaptation state. For modifications, prefer regenerating from the hardware register database rather than hand-editing individual masks.
