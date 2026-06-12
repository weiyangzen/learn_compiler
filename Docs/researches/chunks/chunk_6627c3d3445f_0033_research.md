# Chunk Research: chunk_6627c3d3445f_0033

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 79092-81535

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants only: 300 commented register blocks, each followed by `#define` entries for bit-field `__SHIFT` positions and corresponding `_MASK` values. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk starts in the middle/end of the `DPCSSYS_CR0_RAWAONLANE2` family, covers all visible `DPCSSYS_CR0_RAWAONLANE3` and `DPCSSYS_CR0_RAWAONLANEX` per-lane field masks, then moves into `DPCSSYS_CR0_SUPX` digital/analog supervisor and MPLL control masks. It ends at `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT0`; the next register block begins outside this chunk.

## API Surface

The exported API is the macro namespace consumed by DRM DCN register programming code. Each macro name follows:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

Visible register families:

- `DPCSSYS_CR0_RAWAONLANE2_DIG_*`: tail of lane 2 signal-detect, firmware, lane transceiver mode, RX signal-detect config, TX DCC config, and TX/RX DCC bypass fields.
- `DPCSSYS_CR0_RAWAONLANE3_DIG_*`: lane 3 AFE/RX adaptation, DFE, phase adjust, MPLL coarse tune, power-up status, fast calibration flags, common calibration status, TX/RX override, signal-detect calibration, DCC calibration code, firmware config, transceiver mode, and DCC fields.
- `DPCSSYS_CR0_RAWAONLANEX_DIG_*`: lane-template or indexed-lane equivalents of the lane 3 fields, with matching field layouts for generic lane programming paths.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital fields for ID code, refclk override/input, MPLLA/MPLLB override and ASIC input paths, divider/HDMI clocks, PLL charge-pump fields, supervisor override/output state, level controls, bandgap, power-control status, spread-spectrum clock generation, clock/reset timing, and RTUNE.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, VREF generation, pre-regulators, MPLL A/B miscellaneous controls, override controls, ATB routing, VREG controls, output clock controls, lock controls, PLL charge-pump/loop tuning, and PMIX controls.

Callers are expected to combine these constants with register access helpers elsewhere, usually by shifting field values by `__SHIFT` and masking with `_MASK`, or by using AMD macro helpers that consume `REG_FIELD`-style names.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. A caller selects a hardware register macro from an address header and a field macro from this shift/mask header.
2. The caller packs or extracts field values using the declared shift and mask.
3. Hardware-visible behavior happens only when other code performs MMIO/SMU/register writes using these constants.

The chunk implies control domains but does not implement them: RX adaptation and calibration sequencing, signal detection, TX/RX DCC, MPLL A/B power and lock sequencing, clock/reset power-up timers, spread-spectrum programming, and RTUNE calibration.

## State Represented

The macros describe hardware register state fields, mostly 16-bit masks (`0xFFFFL`, `0xFF00L`, `0x0001L`, etc.). Important state groups visible in this chunk:

- Lane signal-detect and DCC state: `SIGDET_OUT_OVRD`, `SIGDET_OUT_IN`, `RX_SIGDET_CONFIG`, `RX_SIGDET_CAL`, `RX_SIGDET_HF_CODE`, `RX_SIGDET_LF_CODE`, `TX_RX_DCC`, `TX_RX_DCC_BYP_AC_CAP_IN`, `TX_DCC_BANK_ADDR/DATA/CONT`.
- Lane adaptation and equalization state: `RX_ADPT_*`, DFE tap/ref-level/VDAC offset fields, `RX_PHSADJ_*`, `RX_IQ_PHASE_ADJUST`, `RX_ADAPT_DONE`, `FAST_FLAGS`, and `FAST_FLAGS_2`.
- Lane power/status state: `INIT_PWRUP_DONE`, `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`, `MPLL_DISABLE`, `MPLL_BG_CTL`, `LANE_XCVR_MODE_*`.
- Supervisor clock and PLL state: refclk override/input, MPLLA/MPLLB override input and ASIC input fields, divider and HDMI clock controls, SSC peak/stepsize/spread-type fields, MPLL power-control override/status/timer/calibration/DAC fields.
- Analog tuning state: prescaler and RTUNE analog controls, bandgap/VREF/pre-regulator controls, MPLLAB override and control fields for charge pump, loop, VREG, output clock, lock, PLL, and PMIX.
- Calibration and termination state: RTUNE config/status/set/stat fields for RX, TXDN, and TXUP, plus clock/reset power-up timer fields for bandgap and reference regulator sequencing.

Reserved bit fields are explicitly included throughout. These are part of the register layout contract and should generally be preserved or masked according to the generated definitions rather than repurposed by driver code.

## Dependencies

Direct dependencies are preprocessor-only:

- The register address/header counterpart for `dcn_4_1_0` must define the base register names used with these masks.
- AMD DC register helper macros/functions elsewhere depend on consistent naming between address, shift, and mask headers.
- Consumers depend on C preprocessor semantics and integer constants with `L` suffixes; no includes are required inside this chunk.

Semantic dependencies are hardware-facing:

- `RAWAONLANE3` and `RAWAONLANEX` layouts mirror one another for many fields, so generic lane code may depend on field compatibility between concrete lane 3 and template/indexed lane definitions.
- MPLLA and MPLLB supervisor fields are nearly paired; PLL setup code likely expects symmetric fields for A/B clock sources.
- Analog and digital fields are split across `SUPX_DIG_*` and `SUPX_ANA_*`; correct hardware programming may require coordinated writes outside this header.

## Risks

- Because this is a generated mask header, manual edits are high risk. A one-bit shift/mask error can silently misprogram hardware registers.
- Many fields control PLLs, clocks, bandgap/reference generation, RTUNE, signal detect, and RX/TX calibration. Incorrect use can cause display link bring-up failures, unstable clocks, failed signal detection, or bad equalization.
- The repeated `RAWAONLANE3` and `RAWAONLANEX` blocks make copy/paste or generation drift a realistic risk. Any divergence should be checked against the hardware register source, not inferred from local naming alone.
- Reserved fields are named and masked. Callers that write full register values without preserving reserved bits may affect undocumented hardware behavior.
- Some field names expose likely generated typos or vendor spellings, such as `RX_SIGDEF_HF_*`, `TRESH`, `FITER`, and `SUFFLER`. These names are API-stable once generated; correcting spelling locally would break consumers.
- The line window begins after earlier lane 2 definitions and ends before the full RTUNE counter sequence completes, so this report cannot validate family completeness.

## Unresolved Cross-Chunk References

- Earlier chunks are needed for the beginning of `DPCSSYS_CR0_RAWAONLANE2_DIG_*`; this chunk only contains the tail starting at `MPLL_BG_CTL`.
- Earlier chunks likely contain `RAWAONLANE0`, `RAWAONLANE1`, and most of `RAWAONLANE2`; those are needed to confirm lane-to-lane layout symmetry.
- Later chunks are needed for `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG_CNT1`, `RTUNE_TX_CAL_CODE`, and subsequent supervisor fields visible immediately after this line range.
- Address definitions for these registers are outside this `*_sh_mask.h` chunk, so offset/address validation is unresolved here.
- Runtime users of these macros are outside this header; this chunk alone cannot identify which fields are read-only, write-only, write-one-to-clear, or sequencing-sensitive beyond what field names imply.
