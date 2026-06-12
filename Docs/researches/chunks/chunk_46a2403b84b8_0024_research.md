# Chunk Research: chunk_46a2403b84b8_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 56426-59016

## Scope

This chunk is a data-only slice of the generated NBIO 6.1 shift/mask header for AMD GPU register fields. It contains C preprocessor constants for bit shifts and masks under the `DWC_E12MP_PHY_X4_NS_X4_0` PHY namespace, mostly for the `LANEX` lane-common register view and then for raw common-memory register windows.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, after that register's first three shift definitions, and ends inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B0_R18`, before that register's `DATA_MASK` line. Within the requested lines there are 2,591 text lines: 631 register comment markers, 1,960 `#define` lines, 979 visible `__SHIFT` macros, and 981 visible `_MASK` macros. The count mismatch is caused by the requested range beginning and ending mid-register.

## APIs And Data Defined

The exported API surface is a set of preprocessor macros with names shaped as:

- `DWC_E12MP_PHY_X4_NS_X4_0_<REGISTER>__<FIELD>__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_0_<REGISTER>__<FIELD>_MASK`

The values are literal bit positions and masks, generally for 16-bit PHY registers. Most masks use an `L` suffix and occupy ranges within `0x0001L` through `0xFFFFL`.

Major visible register groups are:

- RX adaptation control: `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1` through `_9`, `RST_ADPT_CFG`, status registers for ATT/VGA/CTLE/DFE taps, data/error/bypass VDAC offsets, even/odd slicer controls, and error slicer level fields.
- RX statistics and pattern matching: `LANEX_DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, sample counters, statistic counters 0-6, and calibration/comparator clock controls.
- Digital analog override outputs: TX override, TX termination up/down, TX EQ override outputs 0-4, RX control/power/VCO overrides, RX calibration/DAC/AFE/CTLE/scope/slicer/IQ controls, and analog status fields.
- Lane analog registers: TX override/measurement, TX power/alt-bus/ATB/VBOOST/termination/boost/misc fields, RX ATB/DCC/power/CDR/calibration/term/slicer fields.
- Raw common memory registers: `RAWCMNX_DIG_MEM_CMN2_B0_R0` through `CMN2_B7_R31`, `CMN3_B0_R0` through `CMN3_B7_R31`, and `CMN4_B0_R0` through the partial `CMN4_B0_R18`.

The raw common-memory entries are uniform: each `CMN*_B*_R*` register exposes `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`, except the final `CMN4_B0_R18` entry where only `DATA__SHIFT` is inside this chunk.

## Control Flow

There is no executable control flow in this chunk. The header is consumed by compile-time token-pasting and register helper code elsewhere.

The typical consuming flow is:

1. AMDGPU or PowerPlay code includes `nbio_6_1_sh_mask.h` together with matching NBIO offset/default headers.
2. Register access helpers combine a register offset macro from a companion header with field macros from this file.
3. Code masks and shifts hardware register values using these constants before MMIO reads, writes, or read-modify-write updates.

This chunk therefore influences runtime behavior indirectly. A wrong mask or shift can make a later consumer program the wrong bits in PHY adaptation, RX statistics, analog override, calibration, lane power, CDR, slicer, or raw-memory registers.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state layout.

Consumer-visible state includes:

- RX adaptation state, including CTLE/VGA/attenuation/DFE enables, thresholds, step sizes, initial error values, adaptation reset bits, and adaptation-done/status codes.
- RX slicer and VDAC offset state for even/odd data, error, and bypass paths.
- RX statistics state, including pattern match masks, statistic source selection, valid/loss controls, sample counters, and statistic counters.
- Digital-to-analog override state for TX equalization/termination and RX control, power, CDR/VCO, AFE, CTLE, scope, slicer, IQ, and calibration paths.
- Lane analog state for TX/RX measurement, power, calibration, CDR, termination, and slicer controls.
- Raw common memory data words, modeled as full-width 16-bit `DATA` fields.

The companion default header provides reset/default values for many of these registers, for example the visible RX adaptation defaults around `smnDWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_*_DEFAULT` and raw-memory defaults such as `CMN2_B0_R0`, `CMN3_B0_R0`, and `CMN4_B0_R18`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, `vega12_inc.h`, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` include `nbio_6_1_sh_mask.h`.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`; it contains `smn..._DEFAULT` constants for the same register families.
- Register offsets and access paths are outside this chunk. The mask/shift macros here are only meaningful when paired with the matching register-address definitions and AMDGPU MMIO helper macros.
- The naming pattern mirrors other generated AMD ASIC register headers, including nearby lane-instance variants and DPCS PHY headers. Consumers may rely on exact macro spelling for token pasting.

## Risks And Invariants

- Exact bitfield fidelity is the main invariant. Any numeric change can compile cleanly while causing a consumer to update the wrong hardware bit range.
- Shift/mask pairs must remain aligned. For example, fields such as `CTLE_POLE_OVRD_EN` at shift `0xb` and mask `0x0800L`, or full-width raw-memory `DATA` fields at shift `0x0` and mask `0xFFFFL`, are meaningful as pairs.
- Reserved-field masks are still part of the generated interface. Consumers should generally preserve reserved bits during read-modify-write unless hardware documentation says otherwise.
- Many register groups are repeated and regular. Mechanical edits are risky because a single copied prefix, lane index, bank number, or register number can silently point a field at the wrong PHY block.
- The `LANEX` prefix indicates an aggregate or lane-common view distinct from lane-specific `LANE0`-`LANE3` definitions elsewhere in the same generated file. Mixing these namespaces can produce valid C macros with the wrong hardware target.
- Raw common-memory registers expose opaque `DATA` fields only. This chunk does not decode the semantic meaning of individual data words; treating them as ordinary bitfields would be speculative.
- Chunk-local validation will see unmatched pairs at both boundaries: early `ADPT_CFG_1` shifts are before line 56426, and the `CMN4_B0_R18__DATA_MASK` is after line 59016.

## Unresolved Cross-Chunk References

- Lines before 56426 contain the first part of `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, including `N_WAIT_ASM1`, `FAST_AFE_DFE_SETTLE`, and `CTLE_POLE_OVRD_VAL` shift definitions.
- Lines after 59016 contain `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B0_R18__DATA_MASK` and the remainder of the `CMN4` raw memory bank definitions.
- The source of truth for these generated constants, including why particular fields are reserved or full-width, is not visible in this chunk.
- The actual register addresses, base indices, and MMIO access helper behavior are outside this line range.
- Runtime code that decides when to program adaptation, statistics, analog override, calibration, or raw common-memory registers is outside this chunk.
