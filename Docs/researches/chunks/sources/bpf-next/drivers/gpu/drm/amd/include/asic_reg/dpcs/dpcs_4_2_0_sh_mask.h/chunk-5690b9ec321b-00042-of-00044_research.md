## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style register bitfield mask header for the AMD DPCS 4.2.0 PHY/clocking block. It contains only `#define` constants for `__SHIFT` and `*_MASK` values, so its purpose is to let driver code pack/unpack MMIO register fields without hardcoding bit positions. No executable logic is present here; the file is part of the hardware-programming interface.

Important visible symbol groups:
- `DPCSSYS_CR4_RAWAONLANE3_*`: lane-specific RX/DFE/adaptation controls and status for lane 3. Visible fields cover DFE VDAC/IDAC offsets, reference levels, phase adjust, IQ adjust, adaptation outputs (`*_ADPT_ATT`, `*_ADPT_VGA`, `*_ADPT_CTLE`, `*_ADPT_DFE_TAP[1-5]`), calibration completion (`*_INIT_PWRUP_DONE`, `*_RX_ADAPT_DONE`), fast-mode flags (`*_FAST_FLAGS`, `*_FAST_FLAGS_2`), MPLL disable/status, SIGDET filtering/calibration, override inputs/outputs, firmware config, and TX DCC configuration.
- `DPCSSYS_CR4_RAWAONLANEX_*`: a near-identical macro family for a generic/templated lane-X view. The repetition strongly suggests the driver can address either a concrete lane (`LANE3`) or a parameterized lane block (`LANEX`) with the same field layout.
- `DPCSSYS_CR4_SUPX_*`: supervisor/shared clocking and analog control fields. Visible areas include refclk override, MPLLA/MPLLB divider and HDMI clock overrides, SSC peak/step settings, fractional-N parameters, charge-pump tuning, supervisory override/status, bandgap/prescaler/RTUNE control, power-up timing knobs, MPLL power-control state/timers, spread-spectrum type, analog override outputs, and analog status.
- `DPCSSYS_CR4_LANEX_DIG_ASIC_*`: lane-level ASIC override inputs begin at the end of the chunk, but the section is truncated mid-definition.

Dependencies and integration role:
- This header depends only on the C preprocessor, but practically it is coupled to companion register-address headers and to low-level DRM/AMD PHY code that reads/writes these registers.
- The naming convention is the contract: call sites will combine `value << __SHIFT` and `& *_MASK` to program hardware safely.
- Because this is ABI-adjacent hardware metadata, changes here propagate directly into register programming behavior.

Risks and review points:
- Many registers expose `RESERVED_*` fields; caller code must preserve/clear them correctly. Writing reserved bits is the main hardware-facing risk in this chunk.
- `LANE3`, `LANEX`, and `SUPX` namespaces are similar but target different hardware scopes. Mixing them would silently program the wrong register layout or domain.
- The high duplication between `RAWAONLANE3_*` and `RAWAONLANEX_*` makes generation accuracy critical; any drift would be hard to spot manually.
- Bit widths vary materially across fields: examples include 1-bit status flags, 5-bit phase adjust, 10-bit VGA/DCC values, 13-bit DFE tap values, and full 16-bit raw config words. Callers must mask before shifting.
- The chunk is partial, so any conclusions about file completeness, include relationships, or actual use sites should be verified against adjacent address/usage headers.

Study notes:
- Treat this file as data, not logic. The useful way to read it is by subsystem: lane adaptation/calibration, signal-detect, MPLL/clocking, supervisor/bandgap/RTUNE, then ASIC override paths.
- `FAST_FLAGS` and `FAST_FLAGS_2` are likely key mode-control registers for shortened calibration/adaptation sequences.
- `MPLL*_MPLL_PWR_CTL_*`, SSC, fractional-N, and CP fields are the most timing/clock-sensitive definitions in the visible chunk.
- `OVRD_IN`, `OVRD_OUT`, `ASIC_IN`, and `ASIC_*_OVRD_*` names indicate software-forced paths versus observed hardware state; that distinction matters when tracing bring-up or debug flows.
