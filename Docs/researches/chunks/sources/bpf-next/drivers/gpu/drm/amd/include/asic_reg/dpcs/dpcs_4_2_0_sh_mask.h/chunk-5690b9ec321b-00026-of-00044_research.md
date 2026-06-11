## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0. It defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts, using the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible content covers Display PHY/common-system and per-lane control fields, especially `DPCSSYS_CR2_SUPX_*` supervisor/MPLL registers and `DPCSSYS_CR2_LANEX_*` lane TX/RX registers.

Important symbol groups:

- `DPCSSYS_CR2_SUPX_DIG_MPLLA_*` / `MPLLB_*`: MPLL A/B digital override, ASIC input, SSC, fractional-N, charge pump, clock divider, HDMI clock, power-control, calibration, and status fields.
- `DPCSSYS_CR2_SUPX_ANA_*`: analog supervisor, bandgap, RTUNE, prescaler, MPLL analog control/test/override fields.
- `DPCSSYS_CR2_SUPX_DIG_RTUNE_*`: RTUNE configuration, status, RX/TX set values, timing counters, and calibration code fields.
- `DPCSSYS_CR2_SUPX_DIG_ANA_*_OVRD_OUT`: output override fields connecting digital control to analog MPLL, RTUNE, bandgap, and PMIX paths.
- `DPCSSYS_CR2_LANEX_DIG_ASIC_*`: per-lane ASIC-visible TX/RX inputs, outputs, overrides, equalization, CDR/VCO, clock alignment, loopback/BERT, power-state, power-timing, and DCC DAC controls.
- `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration and status fields for CTLE, VGA, attenuation, DFE taps, thresholds, and adaptation state.

Dependencies are purely preprocessor-level: this file exports constants consumed by C code that performs MMIO register reads/writes elsewhere. There are no functions, structs, includes, or local type dependencies visible in this chunk. The masks use `L` suffix literals, implying they are intended for integer bit operations in kernel C macros/helpers.

Integration role: this header is part of the AMD DRM hardware register-description layer. Driver code can combine these masks and shifts with register offsets from companion headers to program PHY PLLs, lane power states, RX/TX behavior, calibration, and debug/status paths for this DPCS IP block.

Risks and cautions:

- These values are hardware ABI: changing a mask or shift can silently program the wrong hardware bit.
- Many fields are paired override-value plus override-enable bits; using the value bit without the enable bit may have no effect.
- Reserved masks are present; callers should avoid writing reserved bits unless following an exact hardware sequence.
- MPLLA and MPLLB sections are highly parallel but not always identical, so copy/paste assumptions can be dangerous.
- The chunk starts mid-definition and ends mid-definition, so file guards, includes, earlier register fields, and the completion of `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_TAP5_STATUS` are not visible here.

Study notes: treat this file as a map, not behavior. The key task when reading users is to trace each register write back to these `*_MASK` and `*_SHIFT` constants, confirm whether the code preserves reserved bits, and check whether programming sequences respect status/ack fields such as `MPLL_LOCK`, `RTUNE_ACK`, `TX_ACK`, `RX_VCO_CAL_DONE`, and adaptation `ASM1_DONE` indicators.
