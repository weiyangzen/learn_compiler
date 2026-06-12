# Chunk Research: chunk_0f78fe2d060c_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 94918-97326

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for field bit shifts and masks, separated by register-name comments. There are no functions, structs, enums, includes, runtime branches, allocations, locks, or mutable software state in this range.

The range starts mid-register in the `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4` field set and then covers a broad CR4 supervisor/lane register block. It includes the CR4 supervisor MPLLB analog tail, MPLLA/MPLLB digital MPLL power-control and spread-spectrum fields, clock/reset and RTUNE controls, digital-to-analog supervisor override/status fields, a large `DPCSSYS_CR4_LANEX_*` digital lane section for ASIC-facing TX/RX controls, TX/RX power and calibration controls, RX adaptation/statistics fields, analog TX/RX override/status fields, and the start of direct lane analog TX/RX definitions. The chunk ends mid-register after `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES__PHDET_EVEN_REG__SHIFT`; the remaining fields for that register are outside this range.

Within lines 94918-97326, the slice contains 2,168 `#define` directives and 241 visible register-comment groups. Most visible register layouts are 16-bit, with masks such as `0x0001L`, `0x03FFL`, `0xF800L`, or `0xFF00L`.

## APIs And Data Defined

The API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` defines a field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` defines the bit range occupied by the field.
- The macros are designed to be paired with matching `ixDPCSSYS_CR4_*` offset/index symbols in the companion DPCS 4.2.3 offset header.
- Some fields have shifts but no same-field masks visible in this chunk, especially small analog register groups where only reserved or named aggregate fields receive masks.

Major register families visible in this chunk:

- `DPCSSYS_CR4_SUPX_ANA_MPLLB_*`: MPLLB analog control tail registers such as `CTR4`, `CTR5`, `RESERVED1`, and `RESERVED2`, exposing filter, charge-pump/reference, standby, bypass, VREG, DLL/divider, and reserved fields.
- `DPCSSYS_CR4_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR4_SUPX_DIG_MPLLB_*`: mirrored digital MPLL A/B power-control override, status, DAC max range, lock/gearshift/preset/PCLK timers, calibration override, analog DAC output, and SSC spread-type registers.
- `DPCSSYS_CR4_SUPX_DIG_CLK_RST_*`: bandgap/reference power-up timing, fast-wait flags, background/lane/kick-start timing, and VPHUD reference controls.
- `DPCSSYS_CR4_SUPX_DIG_RTUNE_*`: RTUNE debug, config, status, RX/TX up/down set values and status values, timing counters, and TX calibration code.
- `DPCSSYS_CR4_SUPX_DIG_ANA_*`: digital outputs into analog MPLLA/MPLLB, RTUNE, bandgap, PMIX, and analog status paths.
- `DPCSSYS_CR4_LANEX_DIG_ASIC_*`: lane ASIC override inputs/outputs and ASIC mirror inputs/outputs for TX/RX request, data enable, P-state, rate, width, reset, invert, low-power disable, MPLLB selection, detect-RX, HDMI/MPHY modes, RX CDR/SSC/align/disable controls, RX termination/PWM controls, EQ controls, CDR VCO load values, repeat/other-lane synchronization, and OCLA selection.
- `DPCSSYS_CR4_LANEX_DIG_TX_*`: TX power-state layouts for `P0`, `P0S`, `P1`, and `P2`, TX power-up timing, DCC CR bank address/data, DCC DAC control/range/selection/ack/address, clock alignment, and TX LBERT.
- `DPCSSYS_CR4_LANEX_DIG_RX_*`: RX power-state layouts for `P0`, `P0S`, `P1`, and `P2`, RX power-up timing, VCO calibration control/status/time registers, RX alignment and LBERT, CDR controls/status, DPLL frequency/bounds, RX adaptive control config/status, DFE/slicer/DAC offsets, reset selectors, CR bank address/data, and statistic match/control/counter registers.
- `DPCSSYS_CR4_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and analog PWM clock-stable count fields.
- `DPCSSYS_CR4_LANEX_DIG_ANA_*`: digital-to-analog TX/RX override outputs, TX term-code and EQ overrides, RX control/power/VCO/DAC/AFE/scope/slicer/phase/signal-change controls, analog status, RX term-code controls, MPHY and signal-detect overrides, and TX DCC DAC overrides.
- `DPCSSYS_CR4_LANEX_ANA_TX_*` and beginning `DPCSSYS_CR4_LANEX_ANA_RX_*`: direct analog TX measurement, power override, alternate-bus, ATB, DCC, term-code, clock, misc/reserved registers, plus the first RX clock/CDR-deserializer fields.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro expansion followed by runtime register helper use elsewhere:

1. A platform file includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs/dpcs_4_2_3_sh_mask.h` header.
2. Register helper macros or field tables combine an offset/index symbol, a `__SHIFT` symbol, and a `_MASK` symbol.
3. Driver code builds read/modify/write values by shifting field values into position and applying the corresponding mask.
4. The resulting register operations program or inspect DPCS CR4 supervisor/lane hardware through the DPCS/RDPCS control-register access path.

The direct include site visible in the tree is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes both `dpcs_4_2_3_offset.h` and `dpcs_4_2_3_sh_mask.h`. Exact runtime sequencing for CR4 PLL, RTUNE, TX/RX power-state, CDR, DPLL, adaptation, DCC, and analog override operations is not encoded in this header.

## State And Data Effects

This file slice has no software state effects by itself. It does not read memory, write memory, perform MMIO, or allocate storage. It describes hardware register state that downstream code may manipulate.

Important state categories modeled by the macros:

- MPLL A/B digital state: override selection, feedback/pixel clock enable, fast power-up/lock, DTB selection, div10 enable, FSM status, lane-side status, output/feedback clock enable, calibration/reset/analog enable, lock status, timers, DAC range/input/output, and SSC spread-type override.
- Supervisor analog and support state: MPLLB analog control tail, bandgap and reference power-up timing, VPHUD controls, RTUNE calibration controls/status/counters, and digital-to-analog override/status paths.
- TX lane state: ASIC request/acknowledge handshake fields, data enable, P-state, rate, width, reset, clock-ready, detect-RX, HDMI/MPHY mode, TX main/pre/post cursor values, serial/data/refgen/VCM/word-clock/MPLL controls, termination, DCC calibration, clock alignment, loopback, and LBERT.
- RX lane state: request/data/P-state/rate/width and reset controls, CDR/SSC/alignment/disable, LPD/invert/adaptation/termination, RX EQ values, VCO reference/load values, PWM/termination controls, power-state presets, VCO calibration controls/status, DPLL frequency/bounds, RX adaptation thresholds/status for ATT/VGA/CTLE/DFE taps, slicer/DAC offsets, RX statistics, and RX LBERT.
- Analog bridge state: TX/RX analog override outputs, RX AFE/CTLE/scope/slicer/IQ controls, signal-detect thresholds/calibration, TX DCC controls, TX/RX term-code controls, analog status counters/results, and ATB measurement selections.

Many registers expose value bits next to override-enable bits. The data model is therefore not just raw values; it also contains mux/override selectors that decide whether software-forced values or hardware/ASIC-managed values are active.

## Dependencies

- Matching register indexes are defined in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`. Examples visible for this chunk include `ixDPCSSYS_CR4_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` at `0x8061`, `ixDPCSSYS_CR4_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` at `0x9060`, `ixDPCSSYS_CR4_LANEX_DIG_ANA_TX_OVRD_OUT` at `0x90a0`, and `ixDPCSSYS_CR4_LANEX_DIG_ANA_TX_OVRD_OUT_2` at `0x90c4`.
- The visible include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- Runtime access depends on AMDGPU display register helpers and any generated register/field tables that understand the `__SHIFT` and `_MASK` naming convention.
- The line range depends on neighboring chunks for semantic completeness: it begins after earlier `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4` fields and ends before the rest of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES`.
- Sibling generated DPCS headers such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_2_sh_mask.h` contain homologous CR4 field families. They are useful comparison sources but are separate ASIC/IP contracts and should not be substituted for DPCS 4.2.3.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong bit position or mask can silently program the wrong PLL, TX/RX lane, adaptation, CDR/DPLL, DCC, signal-detect, or analog override field.
- Prefixes are semantically significant. `CR4`, `SUPX`, `LANEX`, `MPLLA`, `MPLLB`, `TX`, `RX`, `ASIC_IN`, `ASIC_OUT`, `OVRD_IN`, and `OVRD_OUT` distinguish different hardware paths even when the field names are otherwise mirrored.
- Mirrored MPLLA/MPLLB and TX/RX field groups should retain exact generated symmetry where the hardware layout is mirrored. Manual spelling normalization would break token-paste users.
- Some names contain hardware spelling quirks, for example `FITER`, `TRESH`, and `ORVD`. These are part of the generated API and should not be corrected casually.
- Fields named `RESERVED`, `RESERVED_15_*`, or `NC*` are still generated macros. Consumers should normally preserve reserved bits during read/modify/write unless an authoritative hardware sequence says otherwise.
- Several fields imply side effects or handshakes by name, such as `ACK`, `REQ`, `LOCK`, `CAL_DONE`, `SELF_CLEAR_DISABLE`, `*_CLK`, `*_UPDATE_EN`, and `*_OVRD_EN`. The header does not encode read-only/write-only behavior, write-one-to-clear semantics, timing requirements, or valid enumerated values.
- Many fields are multi-bit values, not booleans. Examples include `DTB_SEL`, `FSM_STATE`, `DAC_IN`, `LOCK_TIME`, `GEARSHIFT_TIME`, `SUP_ANA_TERM_CTRL`, `RTUNE_VALUE`, TX cursor fields, DPLL frequency/bounds, adaptation thresholds, DFE tap codes, VCO counters, scope phase, and signal-detect tune fields.
- The chunk boundaries are not register-aligned. The first visible lines omit the beginning of `MPLLB_CTR4`, and the last visible lines omit masks and later fields for `ANA_RX_CDR_DES`.

## Unresolved Cross-Chunk References

- Previous chunk: the comment and first fields for `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`, including at least the field before visible `CTR_FIL_REG__SHIFT`, are outside this range.
- Previous chunks: earlier CR4 supervisor analog MPLLA/MPLLB setup fields provide context for the MPLLB analog tail visible here.
- Next chunk: the rest of `DPCSSYS_CR4_LANEX_ANA_RX_CDR_DES` is required to complete the final register in this range; only the first four shift definitions are visible here.
- Next chunks: later `DPCSSYS_CR4_LANEX_ANA_RX_*` analog RX, PMA/PCS, interrupt, calibration, or related lane fields may continue the same direct analog lane sequence.
- Offset definitions, reset values, legal field values, access widths, and read/write permissions are outside this chunk.
- Actual driver sequences for enabling overrides, waiting for locks/acknowledgements, updating self-clearing analog controls, and preserving reserved bits are outside this header and must be resolved from consuming code or hardware documentation.
