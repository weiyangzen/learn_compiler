## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.0. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit register layouts, used by low-level DRM/AMD display/PHY code to read, compose, and modify hardware register values safely.

Important symbols are all `#define`s following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible region covers `DPCSSYS_CR1_RAWAONLANE1`, `LANE2`, `LANE3`, generic `LANEX`, and `SUPX` blocks. Lane definitions repeat heavily across lanes and include RX adaptation, DFE, slicer, signal-detect, DCC calibration, TX/RX override, MPLL disable/status, fast calibration flags, firmware config, and transceiver mode fields. `SUPX` definitions cover shared/supervisor controls: ID code, reference clock overrides, MPLLA/MPLLB divider and HDMI clocks, PLL override/ASIC inputs, spread-spectrum parameters, charge pump controls, RTUNE, prescaler, bandgap, and analog MPLL controls.

Dependencies are implicit: this header has no functions, types, includes, or runtime logic in the visible chunk. Consumers depend on exact macro names and numeric constants when programming MMIO/register fields elsewhere. The `L` suffix on masks makes them long integer constants, matching common kernel register macro style.

Integration role: this file acts as ABI-like hardware-description source for AMD display PHY programming. Register access code can use these constants with helpers that shift field values and mask register words. Because the names encode ASIC block, lane, register, and field, this header is likely paired with an address header defining register offsets.

Risks and cautions:

- Values are hardware-contract data; changing masks or shifts can silently break display PHY initialization, clocking, calibration, or link training.
- Many fields are reserved; writers must preserve reserved bits unless hardware documentation explicitly says otherwise.
- The chunk starts mid-definition and ends mid-line, so file guards, includes, addresses, and the complete final field are not visible.
- Lane blocks are nearly duplicated; manual edits risk inconsistent lane-specific definitions.
- Some names appear typo-preserving from hardware specs, such as `TRESH`, `SIGDEF`, and `tunning`; consumers may rely on those exact spellings.

Study notes: treat this as generated register metadata, not algorithmic code. Useful clusters to inspect are `FAST_FLAGS`/`FAST_FLAGS_2` for calibration bypass/acceleration bits, `RX_SIGDET_*` for signal detect thresholds and calibration, `TXRX_OVRD_IN` and `RX_OVRD_OUT_*` for force/override behavior, and `SUPX_DIG_*` for shared PLL/reference-clock control.
