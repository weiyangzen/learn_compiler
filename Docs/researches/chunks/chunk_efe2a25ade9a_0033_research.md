# Chunk Research: chunk_efe2a25ade9a_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 78503-80993

## Scope

This chunk is part of a generated AMD DCN 3.2.0 ASIC register shift/mask header. It contains preprocessor constants only: no functions, structs, enums, storage, or executable statements. The constants describe bitfield positions and masks for `C20_PHY_CR0` raw-lane always-on PHY digital TX/RX registers.

The range contains 2,078 `#define` lines grouped by 413 register-comment headers. It spans:

- The tail of `RAWLANEAON0` RX register fields, starting mid-register at `C20_PHY_CR0_RAWLANEAON0_DIG_RX_DCC_DATA_DIFF_CODE`.
- A large complete `RAWLANEAON1` TX/RX register field block.
- The beginning of `RAWLANEAON2` TX/RX register fields, ending mid-register at `C20_PHY_CR0_RAWLANEAON2_DIG_RX_SETUP_REF_CTLE_IDAC_OFST`.

## APIs and Data Model

The effective API is a macro namespace consumed by AMDGPU/DCN register access code. Each hardware register field is represented by paired macros:

- `...__FIELD__SHIFT` gives the right-shift amount for the field.
- `...__FIELD_MASK` gives the already-positioned bit mask, usually 16-bit masks with an `L` suffix.

Visible macro families include:

- `C20_PHY_CR0_RAWLANEAON0_DIG_RX_*`: RX DCC code, IQ calibration, adaptation result, CDR, override, input, and output masks for lane AON0.
- `C20_PHY_CR0_RAWLANEAON1_DIG_TX_*`: lane AON1 TX firmware state, SRAM record/recovery, CCA loop/wait, startup/continuous algorithm skip controls, fast flags, override inputs, MPLLA/MPLLB DCC calibration banks, calibration-done flags, DCC code summaries, bank select, and TX input fields.
- `C20_PHY_CR0_RAWLANEAON1_DIG_RX_*`: lane AON1 RX startup/continuous algorithm controls, fast flags, VDAC/IDAC calibration offsets, DFE/IQ/DCC bank data, adaptation bank data, RX-to-TX threshold controls, CDR controls, override/input/output fields.
- `C20_PHY_CR0_RAWLANEAON2_DIG_TX_*`: lane AON2 TX block with the same shape as the visible AON1 TX block.
- `C20_PHY_CR0_RAWLANEAON2_DIG_RX_*`: beginning of lane AON2 RX startup/calibration and offset fields through `DIG_RX_SETUP_REF_CTLE_IDAC_OFST`.

Common field patterns:

- Single-register full-width fields use `VAL_MASK 0xFFFFL` or an equivalent `VAL__SHIFT 0x0`.
- Reserved fields are explicitly exposed as `RESERVED_15_*` shift/mask pairs.
- Calibration bank registers repeat over banks 0-3 for DCC full/half data, bypass, phase, IQ calibration, and done bits.
- Adaptation result registers repeat over banks 0-1 for attenuation, VGA, CTLE, DFE taps, DFE tap offsets, IQ, reference error, and adapt-done state.
- Full-rate and half-rate DCC/IQ fields are commonly split into low byte and high byte masks, `0x00FFL` and `0xFF00L`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, which mirrors register-block layout:

1. Finish the previous `RAWLANEAON0` RX calibration/adaptation section.
2. Emit `RAWLANEAON1` TX state/control/calibration macros.
3. Emit `RAWLANEAON1` RX startup, continuous, calibration, adaptation, override, and status macros.
4. Begin the same sequence for `RAWLANEAON2`, covering all visible TX macros and the first RX startup/calibration offset macros.

Consumers use these macros indirectly when constructing register read/modify/write operations, extracting hardware status bits, or populating register-mask tables. A typical access pattern is to combine a register address macro from a sibling register header with the matching `__SHIFT` and `_MASK` macros from this header.

## State and Invariants

The state represented here is hardware bit layout, not software-owned mutable state. Important invariants:

- Each non-reserved field must have a mask aligned with its shift. For example, byte fields shifted by `0x8` use high-byte masks such as `0xFF00L`.
- Register fields are mostly 16-bit wide; reserved masks document unused or unavailable bits and should normally be preserved by read/modify/write code.
- Repeated banked groups must stay structurally consistent across banks and lanes. AON1 and AON2 TX groups visibly use matching names and bit layouts.
- Skip/control fields such as `SKIP_RX_*`, `SKIP_TX_*`, and `FAST_*` are one-bit policy inputs to PHY firmware or hardware sequencing.
- Done/status fields such as `CAL_*_DONE`, `RX_ADAPT_DONE`, `INIT_PWRUP_DONE`, `*_OUT`, and `*_IN` represent hardware-observed state and should not be treated as arbitrary software variables.

## Dependencies

This header depends on the generated AMD ASIC register naming scheme. It does not include other files itself in this chunk, but it is included by AMDGPU and DCN code such as:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`

The same macro names also appear in related generated headers such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`, so edits must account for cross-IP generated consistency rather than treating this file as hand-authored source.

## Risks

- The chunk boundaries are not semantic boundaries. Line 78503 starts after the `HALF_RATE` shift for `DIG_RX_DCC_DATA_DIFF_CODE`, and line 80993 stops before the reserved mask for `DIG_RX_SETUP_REF_CTLE_IDAC_OFST`.
- A single wrong mask or shift can silently corrupt hardware register programming, especially in read/modify/write paths where adjacent reserved or status bits must be preserved.
- The repeated lane/bank structure makes copy-paste or generator drift hard to spot. AON1 and AON2 should remain layout-compatible where the hardware block is replicated.
- Reserved masks are part of the hardware contract. Removing or ignoring them may hide changes in generated register descriptions.
- These macros are untyped preprocessor constants. Call sites receive no compile-time protection against mixing a mask from one lane/register with a shift from another.
- Because the file is generated, manual edits are likely to be overwritten and can diverge from sibling headers generated from the same register database.

## Unresolved Cross-Chunk References

- The full register definition for `C20_PHY_CR0_RAWLANEAON0_DIG_RX_DCC_DATA_DIFF_CODE` begins before line 78503.
- The earlier `RAWLANEAON0` TX and RX register groups are outside this chunk.
- The `RAWLANEAON2` RX register group continues after line 80993, beginning with the missing reserved mask for `DIG_RX_SETUP_REF_CTLE_IDAC_OFST` and then more setup/AFE/banked RX fields.
- Register address macros that pair with these shift/mask macros are in other generated ASIC register headers, not visible in this chunk.
- The hardware programming semantics for calibration, adaptation, CDR, DCC, MPLLA/MPLLB, and override fields are defined by AMD hardware documentation and driver call sites outside this generated mask block.
