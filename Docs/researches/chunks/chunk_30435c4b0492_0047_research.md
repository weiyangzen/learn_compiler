# Chunk Research: chunk_30435c4b0492_0047

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 113706-116078

## Scope

This chunk is a generated-style C header section for AMD NBIO 6.1 DWC E12MP PHY X4 namespace register bit definitions. It contains only preprocessor macros: each register field is exposed as a `__SHIFT` macro and/or a `_MASK` macro. There are no functions, structs, enums, runtime branches, or executable statements in this range.

The chunk covers the end of lane 2 register definitions and the start/majority of lane 3 definitions under the `DWC_E12MP_PHY_X4_NS_X4_3` prefix:

- Tail of `LANE2_DIG_RX_STAT_MATCH_CTL0` masks only.
- Lane 2 RX statistics, digital analog override/status, and analog TX/RX control masks.
- Lane 3 digital ASIC override/input/output mirrors, TX/RX power control, VCO calibration, CDR/DPLL, adaptive equalization, RX statistics, digital analog override/status, and analog TX/RX controls.
- The chunk ends inside `LANE3_ANA_RX_PWR_CTRL1`, after only two shift definitions.

## APIs

The API surface is a set of C preprocessor constants consumed by AMDGPU register programming code. Macro names encode:

- Hardware block and instance: `DWC_E12MP_PHY_X4_NS_X4_3`.
- Lane: `LANE2` or `LANE3`.
- Register group: for example `DIG_RX_STAT`, `DIG_ASIC`, `DIG_TX_PWRCTL`, `DIG_RX_PWRCTL`, `DIG_RX_VCOCAL`, `DIG_RX_CDR`, `DIG_RX_ADPTCTL`, `DIG_ANA`, and `ANA`.
- Register name and field name: split by `__`.
- Macro kind: `__SHIFT` for bit offset and `_MASK` for bit mask.

Representative field families exposed here include:

- RX statistic match/control/counter fields: pattern match fields (`PTTRN_CR1A`, `PTTRN_CR1B`, masks, data masks), statistic counter enables, sample count completion, clock/control flags, and calibration comparator clock controls.
- Lane 2 and lane 3 digital analog override outputs: TX/RX analog enable, reset, clock, data-rate, termination, equalization, VCO, DAC, AFE, CTLE, scope, slicer, IQ phase/sense, calibration DAC, analog status, and signal-change enable masks.
- Lane 3 digital ASIC override and ASIC input/output mirrors: lane, TX, RX, EQ, CDR/VCO, and output status fields for data rate, detect, polarity, equalization, loopback, power, reset, beacon/LFPS, divider, serial, termination, and ready/status bits.
- Lane 3 power-state programming fields: `TX_PSTATE_P0/P0S/P1/P2`, `RX_PSTATE_P0/P0S/P1/P2`, TX/RX power-up timing registers, RX power-up control, and related enable/reset timing fields.
- Lane 3 VCO/CDR/DPLL fields: VCO calibration control/status/time, RX alignment mask, loopback BERT control/error, CDR control/status, DPLL frequency and bounds.
- Lane 3 RX adaptation/equalization fields: adaptation configuration registers, reset adaptation configuration, ATT/VGA/CTLE/DFE tap status, DFE VDAC offset registers, slicer controls, error slicer level, and DFE bypass offsets.
- Lane 3 analog TX/RX controls: TX measurement/override, power override, alternate bus and ATB controls, VBOOST, termination, IBOOST, clock override, miscellaneous TX controls, RX IQ skew ATB, DCC override, and the opening fields of RX power control.

No include guards or register address definitions are visible in this chunk; those are external to this line range.

## Control Flow

There is no runtime control flow. The only ordering is declarative:

1. Complete the visible tail of lane 2 RX statistic match and statistic-counter definitions.
2. Define lane 2 digital analog override/status register fields.
3. Define lane 2 analog TX/RX register fields through `ANA_RX_ATB_VREG`.
4. Define lane 3 digital ASIC override and ASIC mirror fields.
5. Define lane 3 TX/RX power-state and power-up timing fields.
6. Define lane 3 RX VCO calibration, CDR, DPLL, adaptation, and RX statistic fields.
7. Define lane 3 digital analog override/status fields.
8. Define lane 3 analog TX/RX fields, stopping inside `ANA_RX_PWR_CTRL1`.

Consumer code is expected to combine these constants with register reads/writes, usually by masking fields and shifting values into place. This chunk itself does not enforce access order, reset sequencing, or hardware timing.

## State

The macros describe hardware register bit state but store no software state. Most registers in the chunk appear to be 16-bit fields, with masks such as `0x0001L`, `0x00FEL`, `0x7FFFL`, `0x8000L`, and `0xFFFFL`.

Visible state categories include:

- Configuration state: data rates, equalization coefficients, power-state selections, VCO/CDR/DPLL settings, adaptation controls, and analog override values.
- Enable/override state: many fields pair a programmed value with an override-enable bit, such as TX/RX analog override, termination override, VBOOST override, word/MPLL clock override, DCC/AFE override, and adaptation reset controls.
- Status/readback state: RX statistic counters, sample-done bits, CDR/VCO status, analog status, ASIC output mirrors, BERT error fields, and ATT/VGA/CTLE/DFE status fields.
- Reserved bits: numerous `RESERVED_*` masks are included as named fields. Consumers should preserve or avoid writing reserved bits unless a hardware programming sequence explicitly requires otherwise.

## Dependencies

This chunk depends on surrounding generated register headers and driver code for meaning and use:

- Register address macros are not in this chunk. These mask/shift macros must be paired with address definitions elsewhere in the NBIO 6.1 register header set.
- Callers need common AMDGPU register access helpers and field macros from the wider driver tree, such as helpers that compose values with `MASK` and `SHIFT` constants.
- Hardware interpretation depends on the DWC E12MP PHY X4 register specification. The names expose intent but do not document reset values, read/write permissions, side effects, or required sequences.
- Lane 2 and lane 3 definitions are patterned copies. Correct use depends on matching the lane-specific mask/shift macro with the corresponding lane-specific register address.

## Risks

- Because the file is macro-only, type checking is absent. Passing an over-wide field value can silently spill bits unless the caller masks before shifting.
- Misusing lane 2 constants with lane 3 addresses, or vice versa, would compile cleanly while programming the wrong field layout if any lane-specific differences exist.
- Reserved-bit macros make reserved ranges easy to identify, but also make it easy for callers to accidentally write reserved bits if they build whole-register values directly.
- The repeated generated naming is prone to copy/paste mistakes in consumers; similar fields exist across lanes and across override/status mirror registers.
- The line range cuts through register groups at both boundaries, so a chunk-local reader cannot verify complete field coverage for the first and last registers.
- Many fields look like hardware control/status bits with possible side effects (`*_CLR`, reset, calibration, power-up, loopback, BERT, VCO/CDR/DPLL controls). The chunk does not state write-one-to-clear behavior, latch semantics, required delays, or safe sequencing.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_3_LANE2_DIG_RX_STAT_MATCH_CTL0` starts before line 113706. This chunk only includes masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY`; the corresponding shift definitions and any earlier fields are in the previous chunk.
- The lane 2 material is a continuation of earlier lane 2 definitions. Any per-lane register address mapping, earlier lane 2 digital RX statistic definitions, and context for the partially visible first register are outside this chunk.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE3_ANA_RX_PWR_CTRL1` continues after line 116078. This chunk only shows `ovrd_acjt_en` and `acjt_en_reg` shift definitions; masks and additional fields are in the next chunk.
- Lane 3 analog RX definitions likely continue after this chunk with the remainder of `ANA_RX_PWR_CTRL1` and following RX analog registers, so analog RX coverage is incomplete here.
- The merged per-file interpretation should reconcile this chunk with adjacent chunks to confirm whether all lane 2/lane 3 register groups have complete `__SHIFT`/`_MASK` pairs and whether any fields intentionally lack one side of the pair.
