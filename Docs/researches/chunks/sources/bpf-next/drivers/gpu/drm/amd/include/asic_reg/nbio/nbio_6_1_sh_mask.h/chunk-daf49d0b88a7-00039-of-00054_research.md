## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 6.1 ASIC register shift/mask header. It contains C preprocessor constants for bitfield extraction and construction, using the repeated convention:

- `REGISTER__field__SHIFT`
- `REGISTER__field_MASK`

The visible register block is dominated by `DWC_E12MP_PHY_X4_NS_X4_2_*` definitions, likely for a Synopsys DWC E12MP PHY instance under NBIO. The first visible region defines lane 3 analog TX/RX controls: TX power override, alternate bus, ATB measurement selectors, voltage boost, termination codes, iboost code, clock override, miscellaneous analog controls, RX DCC override, RX power controls, calibration muxes, slicer controls, termination, and voltage regulator measurement/override fields.

Important symbols include lane-scoped register names such as `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_VBOOST`, `..._ANA_RX_PWR_CTRL1`, `..._ANA_RX_CAL_MUXA`, and `..._ANA_RX_SLC_CTRL`. Most fields are 16-bit register fields, with reserved upper bytes commonly represented as `RESERVED_15_8_MASK 0xFF00L` and `RESERVED_15_8__SHIFT 0x8`. Multi-bit fields use masks like `0x00FEL`, `0x00F0L`, `0x007CL`, `0x001FL`, or `0x0003L`.

The later visible section is a large sequence of raw common digital memory register aliases, such as `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMN_DIG_MEM_CMN2_B0_R0__DATA_MASK`, continuing through multiple `CMN*`, bank `B*`, and row `R*` combinations. These all expose a single full-width `DATA` field with `SHIFT 0x0` and `MASK 0xFFFFL`, indicating generic 16-bit raw memory-mapped data words rather than named subfields.

There are no functions, structs, includes, or executable logic in this chunk. Its dependencies are implicit: driver code including this header must combine these masks/shifts with register address definitions from companion ASIC headers and with AMDGPU register access helpers. This file’s integration role is ABI- and hardware-facing: the constants must exactly match the hardware register specification, because incorrect shifts or masks would cause bad MMIO programming of PHY, calibration, power, clock, or raw memory registers.

Risks are mainly mechanical and hardware correctness risks. The chunk starts and ends mid-file, including a leading partial token (`08L`) and a truncated final define, so this view cannot prove file syntactic completeness. The repetitive macro names are easy to mistype manually; downstream code relying on these names can silently program the wrong field if a mask/shift pair is copied from a neighboring lane/register. Reserved masks should not be treated as safe writable fields unless other visible code explicitly does so.

Study notes: treat this as generated register metadata, not hand-authored logic. When reading AMDGPU code that uses these constants, verify the paired register address definition, the intended lane/common-memory instance, and whether writes preserve reserved bits via read-modify-write. For the raw `RAWCMN_DIG_MEM_*` blocks, expect indexing or table-driven access patterns elsewhere rather than per-field semantic names.
