## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.2. It defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts under `DPCSSYS_CR2_RAWLANE*` blocks. There is no executable logic here; consumers use these macros to compose, extract, or update hardware register fields.

Important visible symbol groups include:
- `DPCSSYS_CR2_RAWLANE1_*`: tail end of lane 1 PCS override/MPLL/RX/TX definitions.
- `DPCSSYS_CR2_RAWLANE2_*` and `DPCSSYS_CR2_RAWLANE3_*`: repeated lane-local PCS, PMA, FSM, IRQ, TX/RX control, ATE override, loopback, calibration, and equalization bitfields.
- `DPCSSYS_CR2_RAWAONLANE0_*`: beginning of always-on lane 0 analog/adaptation fields such as AFE offsets, DFE offsets, RX phase adjust, MPLL coarse tune, and adaptation values.
- Common field themes: `*_SHIFT`, `*_MASK`, `RESERVED_*`, `RESET`, `REQ`, `ACK`, `RATE`, `WIDTH`, `PSTATE`, `LPD`, `MPLL[A/B]`, RX/TX loopback, IRQ status/clear/mask bits, calibration flags, and RX equalization/adaptation controls.

Dependencies are purely C preprocessor consumers elsewhere in the AMD display or DRM driver. The macros depend on matching register-address definitions from companion headers, because this file only provides field positions and masks, not register offsets or accessors. The `L` suffix on masks makes constants long integer literals.

Integration role: this header is ABI/binary-tooling relevant because incorrect masks or shifts directly change MMIO programming behavior for GPU display PHY/DPCS hardware. The repeated lane 2 and lane 3 blocks indicate per-lane hardware register layouts with mostly identical field maps, enabling shared driver code or generated register access tables to target separate physical lanes.

Risks:
- The chunk begins mid-definition and ends mid-definition, so file-level guards, includes, generator comments, and the final `DPCSSYS_CR2_RAWAONLANE0_DIG_RX_ADPT_CTLE__CTLE_POLE_ADPT_VAL_MASK` value are not visible.
- Many registers expose override, calibration, IRQ-clear, and FSM-control bits; misuse can force PHY state, mask interrupts, or disrupt link training.
- Reserved masks are defined but should not be written casually; preserving reserved bits is important for hardware compatibility.
- Lane repetition creates copy/paste or generation-risk surfaces: a wrong lane prefix or mismatched mask would be hard to detect by type checking.

Study notes: read these macros as a hardware bitfield map. For any field, the value is normally placed with `(value << FIELD__SHIFT) & FIELD__MASK`; single-bit fields have matching shift and one-bit mask. Multi-bit examples include `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, equalization gains/taps, IRQ masks, and FSM jump addresses. The visible layout is dominated by 16-bit register fields, with high bits frequently reserved.
