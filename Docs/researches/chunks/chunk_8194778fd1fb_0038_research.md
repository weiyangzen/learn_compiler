# Chunk Research: chunk_8194778fd1fb_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 91266-93641

## Scope

This chunk is a generated register bitfield header fragment for AMD NBIO 6.1. It contains only preprocessor constants: `#define` entries for field shifts and masks. There are no functions, types, inline helpers, storage declarations, branches, loops, or direct hardware accesses in this range.

The active address block was opened earlier at line 86059 as `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns2_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`; the next address block is not visible until line 108127. This chunk therefore belongs to the DWC E12MP PHY x4 NS register-map area.

## APIs and Exports

The exported API surface is a large set of macro names following the local convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.

The chunk contains 2,140 `#define` lines, mostly paired as 1,071 shift constants and 1,072 mask constants. One extra mask is caused by the chunk beginning and ending in the middle of register definitions. Consumers are expected to combine these with register offsets defined elsewhere, usually through AMDGPU register access macros or generated register descriptor tables.

Main register families covered here:

- Tail of lane 2 RX adaptation control: `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_*`.
- Lane 2 RX statistics and match/count controls: `LANE2_DIG_RX_STAT_*`.
- Lane 2 digital-to-analog override/status fields: `LANE2_DIG_ANA_*`.
- Lane 2 analog TX/RX controls: `LANE2_ANA_TX_*` and `LANE2_ANA_RX_*`.
- Start and broad middle of lane 3 ASIC override/ASIC signal fields: `LANE3_DIG_ASIC_*`.
- Lane 3 TX/RX power-state, power-up, loopback BERT, VCO calibration, CDR, DPLL, adaptation, statistics, and digital analog-control fields: `LANE3_DIG_TX_*`, `LANE3_DIG_RX_*`, `LANE3_DIG_ANA_*`.
- Start of lane 3 analog TX override controls: `LANE3_ANA_TX_OVRD_MEAS`, `LANE3_ANA_TX_PWR_OVRD`, and partial `LANE3_ANA_TX_ALT_BUS`.

## Control Flow

There is no executable control flow. The effective usage flow is compile-time substitution:

1. Driver code includes this header, directly or through ASIC register wrapper headers.
2. Register access code selects a register offset from another generated header.
3. These `_SHIFT` and `_MASK` macros are used to isolate, encode, or decode individual fields in MMIO register values.

Because this is generated constant data, correctness depends on the names and numeric values matching the hardware register specification and the companion offset header.

## State and Hardware Semantics

No C state is stored in this chunk. The constants describe stateful hardware fields in the PCIe/PHY block:

- RX adaptation settings and status include CTLE, VGA, attenuation, DFE tap, slicer level, bypass, reset, and done/status bits.
- RX statistics registers expose pattern matching, sample/count windows, comparator clock controls, and several statistic counters.
- TX analog override fields cover clock shifting, power gating, loopback, termination, equalization, boost, alternate bus, and test/measurement bits.
- RX analog override fields cover power controls, VCO/CDR calibration, DAC control, AFE settings, scope, slicer, IQ phase/sense, ATB measurement, termination, and calibration muxes.
- Lane 3 repeats many lane 2 patterns with a different lane namespace, so driver code may be table-driven across lane instances.

Many fields are named `RESERVED_*`. They are still given masks and shifts, but normal driver code should preserve or ignore reserved bits according to the hardware programming guide rather than writing arbitrary values into them.

## Dependencies

Visible dependencies are structural rather than include-level:

- Depends on the file-level include guard and license/header material outside this chunk.
- Depends on companion register-offset definitions for `nbio_6_1`, likely in adjacent generated `*_d.h` or register-offset headers, because this chunk supplies field metadata but not register addresses.
- Depends on AMDGPU/NBIO code using consistent generated naming conventions for register read/modify/write operations.
- Depends on the generator or source register database preserving field widths and lane numbering consistently across lane 2 and lane 3.

No local includes, enums, structs, or helper macros are declared in this chunk.

## Risks

- Boundary fragmentation: the chunk starts inside `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` and ends inside `LANE3_ANA_TX_ALT_BUS`, so a merged report must recover the missing companion shift/mask lines from adjacent chunks.
- Reserved-bit masks are exported like normal fields. Misuse by hand-written code could alter undocumented hardware behavior.
- The lane 2/lane 3 macro families are highly repetitive; copy-generation or database errors can be hard to spot by review and may affect only one lane instance.
- Field-width assumptions are encoded only by mask literals. Any consumer that shifts without masking, or masks without the matching shift, can write invalid values.
- These constants have no compile-time self-validation against hardware offsets or field widths unless external generator checks exist.

## Unresolved Cross-Chunk References

- Lines before 91266 contain the comment and earlier shift fields for `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, including at least `DFE1_MU`, `DFE2_MU`, and `DFE3_MU`.
- Lines after 93641 contain the remaining mask definitions for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`, including fields after `osc_vph`.
- The source register offsets, include guard close, and any later address blocks are outside this chunk.
- Whole-file consumers and any actual read/write behavior must be found in driver source files or companion generated offset headers, not in this mask-only fragment.
