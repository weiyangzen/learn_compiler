# Chunk Research: chunk_785ff5e2833c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 59669-62029

## Scope

This chunk is a generated bitfield shift/mask slice for the AMD DPCS 4.2.0 register block. It contains only C preprocessor constants for `DPCSSYS_CR2_*` register fields; there are no functions, structs, enums, inline helpers, or executable statements.

The range begins inside the prior register definition, with the final two masks for `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN`, and then covers complete supervisor (`SUPX`) digital and analog PLL/control groups plus lane (`LANEX`) digital ASIC, power, clock, CDR, VCO calibration, and RX adaptation groups. It ends inside `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`, before that register's reserved mask.

## APIs And Data Defined

- The public API surface is macro data shaped as `DPCSSYS_CR2_<block>__<field>__SHIFT` and `DPCSSYS_CR2_<block>__<field>_MASK`.
- The chunk has 2,141 `#define` lines: 1,070 shift constants and 1,071 mask constants. The one extra mask comes from the chunk opening with two trailing masks from the previous register and closing before the last register's final reserved mask.
- It has 220 visible register comment markers. Grouped by prefix, 89 are `DPCSSYS_CR2_SUPX_DIG_*`, 32 are `DPCSSYS_CR2_SUPX_ANA_*`, and 99 are `DPCSSYS_CR2_LANEX_DIG_*`.
- Early `SUPX_DIG` macros describe MPLLA/MPLLB digital override and ASIC input fields: enable, div5 clock, TX clock dividers, standby, VCO frequency, calibration force, fractional-N quotient/remainder/denominator, SSC enable/peak/stepsize, charge-pump proportional/integral controls, prescaler overrides, RTUNE handshakes, level/vboost/vref controls, bandgap controls, and HDMI/divided-clock controls.
- `SUPX_ANA` macros expose analog prescaler, RTUNE, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved fields. Field names are mostly lower-case hardware signal names such as `ctr_standby_mode`, `ovrd_pr_bypass`, `vbg_en`, `gearshift_reg`, and `ctr_upll_reserved`.
- MPLL power-control and SSC generator blocks appear for both MPLLA and MPLLB, including override bits, status bits, DAC max range, lock and pclk-stable timers, calibration fields, and analog DAC output fields.
- Later `SUPX_DIG` blocks define clock/reset power-up timers, RTUNE configuration/status/set/stat fields, TX calibration code, analog override-out groups for MPLLA/MPLLB, RTUNE override-out, analog status, bandgap override-out, and PMIX override-out fields.
- `LANEX_DIG_ASIC_*` macros define per-lane digital ASIC override and ASIC input/output fields for TX and RX. Visible fields include lane power state, TX/RX power good, reset, serial/parallel enable, data enable, impedance control, swing/emphasis/pre/post cursor settings, RX equalizer settings, VCO control, CDR control, detect/done/status bits, and OCLA selection.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*` macros define TX/RX power-state recipes (`P0`, `P0S`, `P1`, `P2`) and power-up timing fields. TX power control also includes DCC DAC bank/address/data/range/ack fields and TX clock-align/LBERT control.
- The ending `LANEX_DIG_RX_*` groups cover RX VCO calibration control/time/status, XAUI comma mask, LBERT control/error, CDR controls/status, DPLL frequency/bounds, adaptation configuration, adaptation reset bits, and adaptation status for ATT, VGA, CTLE, DFE taps 1-5, and even/odd DFE data VDAC offsets.

## Control Flow

There is no direct runtime control flow. Consumers include this header and use the constants in register update macros or MMIO helper code to extract, compose, or update register fields.

The typical consuming flow is:

1. A DPCS 4.2.0 source file includes this `*_sh_mask.h` header together with the matching offset header.
2. Register table macros paste a register and field name into the `__SHIFT` and `_MASK` macro names.
3. Read/modify/write helpers shift values by `__SHIFT`, constrain them with `_MASK`, and write the result to the hardware register address supplied by the offset header.
4. Status paths read registers, mask off fields such as PLL lock, RTUNE done, VCO calibration done, CDR lock, LBERT errors, or adaptation done bits, and branch in implementation code outside this chunk.

This chunk therefore influences control flow indirectly. Incorrect constants can make later polling loops observe the wrong status bit, make setup code program the wrong control bits, or make override enables affect unintended fields.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state fields for PLLs, clocks, bandgap/RTUNE, power sequencing, TX/RX analog controls, CDR/DPLL, calibration, LBERT, and RX adaptation.
- Many registers have explicit `*_OVRD*`, `*_OVR_EN`, or `*_OVRD_EN` fields. Consumers must pair a value field with the corresponding override-enable bit; otherwise a write may not take effect or may unexpectedly bypass normal hardware control.
- Several fields are split across adjacent registers, such as SSC peak/stepsize high and low portions, fractional-N quotient/remainder/denominator, multi-register MPLL override-out groups, long power-up timers, DPLL bounds, and per-tap DFE status. Correct state interpretation depends on combining fields outside this header.
- Reserved fields are exposed with masks and shifts. They are part of the generated API but should generally be preserved during read/modify/write unless the hardware programming guide says otherwise.

## Dependencies

- The matching offset header is expected to provide the register addresses for these field definitions, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- Consumers depend on AMDGPU/DC register helper macros that combine `__SHIFT` and `_MASK` values with MMIO read/write/update operations. This header does not define those helpers.
- The constants are ASIC-contract data for DPCS 4.2.0 CR2 supervisor and lane blocks. Their meaning depends on the hardware register database or generated source used to produce this header.
- Neighbor chunks in this same file define adjacent fields for the partially visible opening and closing registers, plus other DPCS instances/lanes with similar naming patterns.
- Driver code that programs DisplayPort/PHY link bring-up, PLL setup, power sequencing, CDR/VCO calibration, RX detection/equalization, and diagnostic LBERT/OCLA paths may include or indirectly reference this macro set.

## Risks And Invariants

- Numeric masks and shifts must match the generated hardware specification exactly. A single bit error can affect PHY bring-up, PLL lock, lane power state, TX output levels, RX adaptation, or status polling.
- Register and field names are part of the macro API. Token-pasting users can break at compile time if a suffix, instance prefix, or field spelling changes.
- `__SHIFT` and `_MASK` pairs must remain coherent. For most visible fields the mask equals the field width placed at the shift position; chunk-local validation must account for the opening and closing partial registers.
- `SUPX` and `LANEX` are generic instance-style prefixes. Consumers must bind them to the intended supervisor/lane instance via the offset/header inclusion pattern; these macros alone do not encode a concrete physical lane number.
- Override registers are especially sensitive because they can bypass normal hardware sequencing. Setting value bits without the matching enable bit may be ineffective; setting enable bits with stale values may force unsafe PHY behavior.
- Reserved masks should not be treated as safe writable fields. Generated headers expose them for completeness, but driver updates should preserve reserved bits unless explicitly specified.
- Repeated MPLLA/MPLLB and TX/RX P-state shapes are intentionally similar. Copy/paste or generator drift between A/B PLLs or P0/P0S/P1/P2 fields would compile while programming the wrong hardware behavior.
- This slice is not a standalone syntactic unit of the register map. It starts after the `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN` shifts and ends before the final mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST`.

## Unresolved Cross-Chunk References

- Lines before 59669 contain the beginning of `DPCSSYS_CR2_SUPX_DIG_MPLLA_CP_OVRD_IN`, including the register comment and shift definitions for the masks visible at this chunk's first two lines.
- Lines after 62029 contain the missing reserved mask for `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_DFE_DATA_ODD_VDAC_OFST` and the continuation of RX adaptation/remaining DPCS field definitions.
- Absolute register addresses and base-index/instance selection are outside this `*_sh_mask.h` slice and must be resolved through the matching DPCS 4.2.0 offset header and generated base-address data.
- Actual sequencing rules for PLL programming, RTUNE, power-state transitions, CDR/VCO calibration, RX adaptation, and LBERT/OCLA diagnostics are not present here; they must be inferred from consuming driver code and hardware documentation.
- The generator inputs for this ASIC register map are not visible in the chunk, so field naming quirks such as `ASM1_DON`, `ctr_rc_fiter`, and lower-case analog fields should be treated as generated contract names rather than corrected manually.
