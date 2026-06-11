## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DRM ASIC register bitfield header for DPCS 3.1.4. It defines C preprocessor macros for register field shifts and masks, mostly 16-bit fields with `L`-suffixed hex masks. The visible content is only shifts/masks, not register addresses or executable code.

Important symbol families visible here:

- `DPCSSYS_CR1_RAWAONLANE3_*` and `DPCSSYS_CR1_RAWAONLANEX_*`: per-lane RAWAON lane fields for RX adaptation, DFE taps, slicer controls, MPLL disable/status, TX/RX overrides, signal-detect filtering/calibration, firmware adaptation/calibration config, and lane transceiver mode.
- `DPCSSYS_CR1_SUPX_*`: shared supervisor/reference/PLL fields, including refclk overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLL fractional/SSC/charge-pump settings, ASIC input mirrors, bandgap/RTUNE controls, MPLL power-control state/timers/calibration/status, and analog override/status fields.
- `DPCSSYS_CR1_LANEX_*`: generic lane TX/RX ASIC override and ASIC input/output fields, including loopback, TX request/rate/width/cursors, RX request/rate/width/CDR/equalization/termination, OCLA controls, and TX power-state definitions.

Dependencies are purely textual: consumers need matching register-address definitions and MMIO read/modify/write helpers elsewhere. This header supplies constants such as `FIELD__SHIFT` and `FIELD_MASK`; it does not define types, inline helpers, validation logic, include guards, or register access code in the visible chunk.

Integration role is hardware-interface plumbing. Driver code can combine these masks/shifts with register addresses to program DisplayPort/HDMI PHY behavior: lane power sequencing, RX adaptation, signal detection, PLL setup, spread-spectrum clocking, RTUNE calibration, and TX/RX override paths. The `LANE3` and `LANEX` groups show duplicated layouts for a concrete lane and a generic lane instance.

Risks and cautions:

- The chunk begins and ends mid-definition, so boundary lines are incomplete and should not be treated as independently valid.
- Many fields are `RESERVED_*`; consumers must preserve reserved bits during read-modify-write.
- Macro spellings such as `TRESH`, `SIGDEF`, and `ORVD` appear in symbol names; these are likely generated/hardware-spec names and should not be casually renamed.
- MPLLA/MPLLB and lane3/lanex definitions are highly symmetric, making copy/paste or wrong-lane usage easy.
- There is no type safety: incorrect masks, shifts, or register pairing would compile but could misprogram hardware.

Study notes: read this as a hardware register map fragment, not normal application code. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; field width can be inferred from the mask. Focus on register families first, then on paired override/value-enable fields, especially where a value bit is adjacent to an override-enable bit.
