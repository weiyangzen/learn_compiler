# Chunk Research: chunk_4c093ba77dbf_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 116079-118803

## Scope

This chunk is part of a generated AMD NBIO ASIC register shift/mask header. It contains preprocessor constants only: no functions, types, storage objects, or executable control flow are defined here. The visible macro namespace is for `DWC_E12MP_PHY_X4_NS_X4_3`, covering the tail of lane 3 analog RX power control fields followed by analog RX diagnostic/control registers and raw common digital memory windows.

The chunk contains 1,861 `#define` lines: 930 `__SHIFT` defines and 931 `_MASK` defines. The one-extra mask is caused by a chunk boundary that includes the `DATA__SHIFT` for `RAWCMN_DIG_MEM_CMN5_B2_R20` at line 118803, while its `DATA_MASK` appears in the next chunk.

## APIs And Exports

The exported API surface is the C preprocessor macro set consumed by driver code and register helper macros. Each named field normally has two constants:

- `<register>__<field>__SHIFT`: bit offset for the field within the register value.
- `<register>__<field>_MASK`: bit mask for extracting or composing that field.

Visible analog RX lane 3 register groups include:

- Tail of `LANE3_ANA_RX_PWR_CTRL1`: override and register bits for clock, LOS, and AFE enable, plus masks for ACJT, clock, LOS, AFE, and reserved upper bits.
- `LANE3_ANA_RX_ATB_REGREF`: ATB sample selection and regref override bits for slicer/scope/clock and calibration mux measurement.
- `LANE3_ANA_RX_CDR_AFE`: ATB RX measurement selector plus phase detector odd/even/fall/rise bits.
- `LANE3_ANA_RX_PWR_CTRL2`: DFE, deserializer, and loopback enable override/register bits.
- `LANE3_ANA_RX_MISC_OVRD`: word clock, LOS LFPS, and short-detect override/register bits.
- `LANE3_ANA_RX_CAL_MUXA` and `LANE3_ANA_RX_CAL_MUXB`: calibration mux selectors and override bits, including DFE tap enable control for mux B.
- `LANE3_ANA_RX_ATB_MEAS1` and `LANE3_ANA_RX_ATB_MEAS2`: ATB measurement mux and vreg/gain detector/vco observation bits.
- `LANE3_ANA_RX_TERM`: RX termination and IQ phase adjustment override bits.
- `LANE3_ANA_RX_SLC_CTRL`: odd/even slicer control fields.
- `LANE3_ANA_RX_ATB_VREG`: vreg/slicer/regref override and measurement bits.

Visible raw common digital memory groups expose a uniform `DATA` field:

- `RAWCMN_DIG_MEM_CMN2`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN3`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN4`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN5`: banks `B0`-`B1`, rows `R0`-`R31`, and bank `B2` rows `R0`-`R20` partially visible.

For each fully visible raw memory row, `DATA__SHIFT` is `0x0` and `DATA_MASK` is `0xFFFFL`, indicating the entire 16-bit register is data payload.

## Control Flow

There is no runtime control flow in this chunk. The effective compile-time flow is textual inclusion: consumers include this header, then use the generated macro names to form register writes, reads, masks, and field shifts. Ordering is only relevant for human/generated grouping and for avoiding duplicate macro names; there are no conditional compilation blocks in the requested range.

## State And Data Model

The state represented here is hardware register bit layout, not program state.

Analog RX lane 3 registers model small bitfields in 16-bit register words. The lower byte typically contains active control, override, or measurement selector fields. Many registers reserve bits `15:8` via `RESERVED_15_8_MASK 0xFF00L`, so consumers should avoid writing arbitrary values into those reserved bits unless the hardware programming sequence explicitly requires it.

Raw common digital memory entries model indexed memory-like registers. The naming pattern encodes memory region (`CMN2` through partial `CMN5`), bank (`B<n>`), and row (`R<n>`). Each entry is treated as a full-width 16-bit `DATA` register, so any higher-level addressing or sequencing is outside this chunk.

## Dependencies

This chunk depends on the surrounding generated header for:

- Register address macros or offset definitions that pair with these shift/mask macros.
- Earlier/later macros for the same generated namespace, especially the complete `LANE3_ANA_RX_PWR_CTRL1` definition and the continuation of `RAWCMN_DIG_MEM_CMN5`.
- Driver helper conventions that expect AMD register fields to be named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.

No external headers are included directly in this line range. The macros are standalone numeric constants, but meaningful use requires the rest of the ASIC register package and hardware programming code.

## Risks

The main risk is silent hardware misprogramming if any generated mask or shift is wrong. These macros are generally used in low-level register access paths where the compiler cannot validate that a field belongs to the intended register.

Boundary truncation is visible in this chunk. It starts after the first two `LANE3_ANA_RX_PWR_CTRL1` shift definitions and ends before the mask for `RAWCMN_DIG_MEM_CMN5_B2_R20`. Any merge or analysis that treats this chunk as standalone could report false incompleteness unless it reconciles adjacent chunks.

The raw memory definitions are highly repetitive. Manual edits would be error-prone, especially because all rows share identical field layout and differ only by bank/row name. This file should be treated as generated source; regeneration from the authoritative register database is safer than hand patching individual constants.

Reserved field masks such as `RESERVED_15_8_MASK` document occupied/reserved ranges, but they do not enforce safe writes. Consumers must still preserve or explicitly program reserved bits according to hardware guidance.

## Unresolved Cross-Chunk References

The `LANE3_ANA_RX_PWR_CTRL1` register begins in the previous chunk. Lines 116077-116078 contain `ovrd_acjt_en__SHIFT` and `acjt_en_reg__SHIFT`; this chunk begins at line 116079 with later shift fields and then the masks for the same register.

The `RAWCMN_DIG_MEM_CMN5_B2_R20` register continues in the next chunk. This chunk ends at `DATA__SHIFT` on line 118803; the matching `DATA_MASK 0xFFFFL` is on line 118804 outside the requested range.

`RAWCMN_DIG_MEM_CMN5` is only partially covered. Banks `B0` and `B1` are complete, bank `B2` is visible through row `R20` only, and later rows/banks must be resolved from subsequent chunks.

Register address definitions and any consumers that compose these masks into MMIO/indirect-register operations are outside this chunk, so exact call sites and runtime programming sequences remain unresolved.
