## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register field mask/shift header. It defines preprocessor constants for 16-bit register bitfields under `DPCSSYS_CR3_*`, especially raw always-on lane PHY/DIG blocks and supervisor (`SUPX`) digital/analog control blocks. Each register field generally has paired `__SHIFT` and `_MASK` macros for extracting or composing values.

Important symbol groups visible here:

- `DPCSSYS_CR3_RAWAONLANE2_*`, `...LANE3_*`, and `...LANEX_*`: repeated lane register definitions for receiver adaptation, DFE offsets, slicer control, calibration status, TX/RX overrides, signal detect, DCC calibration, firmware config, lane mode, and TX DCC controls.
- `DPCSSYS_CR3_SUPX_DIG_*`: supervisor digital controls for ID codes, reference clock overrides, MPLLA/MPLLB clock/divider/HDMI override inputs, PLL SSC/fract-N fields, charge pump settings, ASIC input mirrors, power/level overrides, and status/handshake signals.
- `DPCSSYS_CR3_SUPX_ANA_*`: analog supervisor and MPLL control fields for prescaler, RTUNE, bandgap, VREF, MPLL A/B miscellaneous controls, override, ATB, regulator, output clock, and lock controls.

The file has no functions, types, includes, or executable logic in the visible chunk. Its dependency surface is purely macro-based: downstream AMDGPU/DCN code can include it and use these constants with register access helpers to perform read-modify-write operations. The `L` suffix on masks makes these integer constants long literals, which matters for C preprocessor arithmetic but still represents 16-bit field masks in this region.

Integration role: this header is ABI/binary-tooling relevant in the sense that it encodes hardware register layout. Correctness depends on exact bit positions and masks matching the ASIC register specification. Lane-specific macros are duplicated with only lane suffix changes, suggesting consumers may either reference exact physical lanes (`LANE2`, `LANE3`) or generic lane templates (`LANEX`) elsewhere.

Risks and gotchas:

- The chunk begins mid-token (`e DPCSSYS...`), so the first visible line is not reliable as standalone source.
- Many registers expose override-enable plus override-value pairs; setting value bits without enable bits may have no effect, while setting enable bits incorrectly can bypass normal hardware/firmware control.
- Reserved masks are defined alongside active fields. Callers should avoid writing arbitrary values into reserved bits unless the hardware spec explicitly requires preserved values.
- Repeated lane blocks are highly regular, so copy/paste or generator errors would be hard to spot by review. Mask/shift consistency is the main thing to audit.
- Some fields span multiple registers, such as SSC peak/stepsize high and low parts, or fractional PLL quotient/remainder/denominator. Consumers must combine them with the documented ordering.
- Several names indicate calibration, RTUNE, PLL, signal detect, and power-up state. Misprogramming these fields could affect link bring-up or display PHY stability.

Study notes: read these macros as a register-map dictionary, not behavior. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; a consumer usually shifts a field value by `SHIFT` and masks with `MASK`. The visible region is mostly about DisplayPort/HDMI PHY lane calibration and PLL/supervisor control for CR3, with lane-local analog front-end adaptation on one side and shared MPLL/reference-clock control on the other.
