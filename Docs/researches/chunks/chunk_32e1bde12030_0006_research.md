# Chunk Research: chunk_32e1bde12030_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 14275-17085

## Scope

This chunk is a generated AMD NBIO 6.1 ASIC default-value header segment. It contains only C preprocessor definitions of reset/default constants; there are no functions, structs, enums, includes, runtime branches, or executable statements in the requested range.

The entire slice stays under the `smnDWC_E12MP_PHY_X4_NS_X4_2_..._DEFAULT` namespace and contributes 2,811 well-formed `#define` macros. The covered hardware area is a Synopsys/DesignWare-style E12MP PCIe PHY x4 instance, specifically the tail of lane 3 definitions, common RAWCMN memory/program tables and PLL controls, raw per-lane digital controls for lanes 0-3, supervisor/common analog controls, lane-generic `LANEX` controls, and the beginning of the `RAWCMNX` common memory/program tables.

The chunk starts mid-block at `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_STAT_CNT_1_DEFAULT` and ends mid-block at `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B0_R13_DEFAULT`.

## APIs And Register Families

The visible API is the macro namespace exported to NBIO/PCIE PHY code. Consumers include this generated header and use these names as symbolic default/reset values, normally alongside address constants from `nbio_6_1_offset.h`, SMN constants from `nbio_6_1_smn.h`, and field masks/shifts from `nbio_6_1_sh_mask.h`.

Major macro groups in this chunk:

- `LANE3_DIG_RX_STAT`, `LANE3_DIG_ANA_*`, and `LANE3_ANA_*` at lines 14275-14338. These finish lane 3 receive statistics, digital-to-analog override outputs, analog TX controls, analog RX controls, calibration muxes, ATB measurement registers, termination, slicer, CDR/AFE, and status defaults.
- `RAWCMN_DIG_MEM_CMN2` through `RAWCMN_DIG_MEM_CMN6` at lines 14339-15586. These are dense memory/table rows named `B<n>_R<n>`, mostly complete 8-bank by 32-row tables for CMN2-CMN5, plus CMN6 through bank 6.
- `RAWCMN_DIG_CMN_CTL`, `RAWCMN_DIG_MPLLA_*`, and `RAWCMN_DIG_MPLLB_*` at lines 15587-15593. These expose common control and MPLLA/MPLLB bandwidth and spread-spectrum override defaults.
- `RAWLANE0` through `RAWLANE3` at lines 15594-16065. Each raw lane repeats the same digital subfamilies: PCS override/status/lane-number defaults, FSM override and calibration status defaults, AON analog front-end/adaptation controls, IRQ controls, PMA overrides, TX controls, and RX controls.
- `SUPX_DIG_*` and `SUPX_ANA_*` at lines 16066-16138. These cover supervisor/shared PHY defaults such as ID code, refclk override, MPLLA/MPLLB digital override/status/spread-spectrum controls, ASIC/lane-level interfaces, analog PLL override/status outputs, RTUNE controls, and analog switch/BG controls.
- `LANEX_DIG_*` and `LANEX_ANA_*` at lines 16139-16303. These are lane-generic defaults for ASIC lane override/status, TX power/LBERT controls, RX power states, RX adaptation/filter/equalization/statistics controls, digital analog override outputs, and analog TX/RX measurement and calibration controls.
- `RAWCMNX_DIG_MEM_CMN2` through the beginning of `RAWCMNX_DIG_MEM_CMN5` at lines 16304-17085. CMN2-CMN4 are complete 8-bank by 32-row tables; CMN5 is partial, ending at `B0_R13`.

The defaults are mostly 16-bit-looking hexadecimal constants padded to 32-bit form. The most common values are `0x00000000`, `0x00000001`, `0x00000080`, `0x000001af`, `0x000001b6`, and table/control opcodes such as `0x0000080e`, `0x00000800`, `0x0000ffff`, and `0x000029ad`.

## Control Flow

There is no runtime control flow. The declarative flow is purely lexical:

1. The previous chunk leaves off in the middle of `LANE3_DIG_RX_*` definitions.
2. This chunk completes lane 3 status/analog defaults.
3. It moves through long common memory/program tables (`RAWCMN_DIG_MEM_*`), then common PLL controls.
4. It repeats a regular per-lane register layout for `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, and `RAWLANE3`.
5. It defines shared supervisor/common defaults under `SUPX`.
6. It defines lane-generic `LANEX` defaults.
7. It starts the extended/common `RAWCMNX_DIG_MEM_*` tables and stops partway through `RAWCMNX_DIG_MEM_CMN5`.

The repeated families are patterned rather than algorithmic. C preprocessing does not loop over lanes or banks here; every default is an independent global macro.

## State

This chunk has no mutable program state. Its compile-time state is the set of preprocessor symbols it adds to any translation unit that includes the header.

Important encoded state includes:

- Default/reset values for PHY lane 3 receive statistic counters and status controls, including counters defaulted to zero and status/clock controls such as `CAL_COMP_CLK_CTL_DEFAULT` set to `0x00000019`.
- Analog and digital override defaults for lane 3, raw lanes, supervisor/common PLLs, and lane-generic controls. Most override outputs are zero, while selected calibration or analog defaults are nonzero, for example RX DAC/slicer/IQ controls, TX termination, CDR/AFE, and RX power-state defaults.
- Large embedded memory/program tables under `RAWCMN_DIG_MEM_*` and `RAWCMNX_DIG_MEM_*`. These contain structured rows and banks, not obvious scalar control defaults. Many repeated values such as `0x00000181`, `0x00000182`, `0x00000183`, `0x000001af`, `0x00000800`, `0x00000807`, `0x000029ad`, and branch-like/table-like constants appear across banks.
- Per-lane replicated defaults. `RAWLANE0` through `RAWLANE3` have the same register naming surface and broadly similar default values, but the constants should still be treated as generated per-lane data rather than inferred mechanically.
- Generic `LANEX` defaults that appear to represent lane-template controls distinct from numbered `RAWLANE*` instances.

Because these symbols are global preprocessor names, any wrong default affects all code compiled against this NBIO 6.1 generated header.

## Dependencies

This chunk depends on the surrounding generated ASIC register header set:

- `nbio_6_1_default.h` outside this range provides the copyright, include guard `_nbio_6_1_DEFAULT_HEADER`, earlier NBIO/PCIe/PHY default families, and later defaults after `RAWCMNX_DIG_MEM_CMN5_B0_R13_DEFAULT`.
- `nbio_6_1_sh_mask.h` defines bitfield shifts and masks for the same register names without the `smn` prefix and without `_DEFAULT`. For example, field masks exist for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_STAT_CNT_1`, `RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, `LANEX_DIG_RX_PWRCTL_RX_PSTATE_P0`, and `RAWCMNX_DIG_MEM_CMN5_B0_R13`.
- `nbio_6_1_offset.h` and `nbio_6_1_smn.h` are the likely companion sources for addresses or SMN offsets; this default header alone does not tell a consumer where a register lives.
- Runtime AMDGPU/NBIO code must decide when a reset/default constant should be compared, programmed, ignored, or used as documentation. This header itself performs no register access.
- Hardware semantics depend on the generated NBIO 6.1 register database. The names suggest PCIe PHY/SerDes state, PLL, RTUNE, AON, PMA, PCS, IRQ, TX/RX, and table-memory meanings, but the defaults do not explain access permissions or side effects.

## Risks And Edge Cases

- The line range is split across generated blocks. It starts after `LANE3_DIG_RX_STAT_STAT_CNT_0_DEFAULT` in the previous chunk and ends before the rest of `RAWCMNX_DIG_MEM_CMN5` in the next chunk.
- The dense `RAWCMN_DIG_MEM_*` and `RAWCMNX_DIG_MEM_*` rows look like generated microcode/table data. Manual edits, sorting, deduplication, or arithmetic reconstruction would be risky because repeated values may be intentional opcodes, addresses, literals, or table delimiters.
- Repeated lane families are similar but should not be assumed identical. Small generated differences in defaults such as lane numbers, status encodings, or calibration values may be meaningful.
- Several defaults encode reserved/all-ones/all-zero fields, such as `0x0000ffff`, `0x00008000`, `0x000003ff`, and `0x00000cff`. Writing these as operational values without consulting masks and hardware access rules could set reserved bits.
- Prefix naming is easy to confuse: `RAWCMN` and `RAWCMNX` are distinct families, and numbered `RAWLANE0..3` definitions are distinct from generic `LANEX` definitions.
- The file provides defaults, not offsets. A consumer that mistakes these constants for addresses would be incorrect even though the macro names include SMN-style prefixes.
- No compile-time validation checks that every `_DEFAULT` macro has a matching offset or mask definition. Cross-file consistency relies on the generator and build coverage.

## Unresolved Cross-Chunk References

- The beginning of the lane 3 RX statistic block, including earlier `LANE3_DIG_RX_STAT_*` and `LANE3_DIG_RX_ADPTCTL_*` defaults, is in chunk `chunk_069c33731a34_0005`.
- The remainder of `RAWCMNX_DIG_MEM_CMN5`, any subsequent `RAWCMNX` tables, and the file ending are in chunk `chunk_b1d898f7de06_0007` and later chunks.
- The full meaning of table rows like `RAWCMN_DIG_MEM_CMN2_B0_R0` and `RAWCMNX_DIG_MEM_CMN4_B7_R31` is not derivable from this default chunk alone.
- Address mappings and access paths for the macros require companion NBIO 6.1 offset/SMN headers and runtime AMDGPU NBIO/PCIe PHY code outside this chunk.
- Bit-level interpretation requires `nbio_6_1_sh_mask.h`; this chunk only records reset/default values.
