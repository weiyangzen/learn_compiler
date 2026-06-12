# Chunk Research: chunk_c1c1ee9e80e0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 5832-8641

## Scope

This chunk is a generated NBIO 6.1 register-default header slice. It is entirely C preprocessor data: 2,810 `#define` constants with no comments, structs, enums, functions, inline helpers, or executable statements.

The range starts inside the default set for `smnDWC_E12MP_PHY_X4_NS_X4_0_LANE3`, after the first lane 3 ASIC override defaults were introduced in the previous chunk. It then covers common-memory tables, raw lane defaults for lanes 0-3, supervisor/common PHY defaults, wildcard `LANEX` defaults, and the beginning of `RAWCMNX` common-memory defaults. The final visible macro is `smnDWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B5_R16_DEFAULT`; the `RAWCMNX_DIG_MEM_CMN4` and later `RAWCMNX_DIG_MEM_CMN5/CMN6` sequences continue in the next chunk.

## APIs And Data Defined

The API surface is a set of public macro constants named `smnDWC_E12MP_PHY_X4_NS_X4_0_<block>_DEFAULT`. Each macro expands to a 32-bit hexadecimal reset/default value for an SMN-visible NBIO/PCIe PHY register or table entry.

Visible macro families by prefix:

- `LANE3`: 156 defaults for lane 3 digital ASIC, TX power, RX power/calibration/CDR/DPLL/adaptation/statistics, digital analog override/status, and analog TX/RX controls.
- `RAWCMN_DIG_MEM_CMN2` through `RAWCMN_DIG_MEM_CMN6`: 1,248 table defaults, mostly dense `B<n>_R<n>` entries. `CMN2` through `CMN5` are complete 256-entry banks in this chunk; `CMN6` is visible from `B0_R0` through `B6_R31`.
- `RAWCMN_DIG_*`: 7 non-memory common control defaults for common control and MPLLA/MPLLB bandwidth/SSC controls.
- `RAWLANE0` through `RAWLANE3`: 472 defaults. Each lane has the same generated shape: PCS transfer, FSM, AON AFE/DFE/RX/MPLL/RTUNE/init/lane/adaptation, IRQ control, PMA transfer, TX control, and RX control defaults.
- `SUPX`: 73 supervisor/common PHY defaults, including ID code, reference clock override, MPLLA/MPLLB override/ASIC/analog/SSC defaults, RTUNE defaults, switch/power/misc controls, and analog bias-generator related defaults.
- `LANEX`: 165 wildcard lane defaults mirroring the concrete lane shape for generic lane programming: ASIC override/input/output, TX/RX power and calibration, RX CDR/DPLL/adaptation/statistics, digital analog overrides, and analog TX/RX controls.
- `RAWCMNX_DIG_MEM_CMN2` through part of `RAWCMNX_DIG_MEM_CMN4`: 689 wildcard/common-memory table defaults. `CMN2` and `CMN3` are complete 256-entry banks; `CMN4` is visible through `B5_R16` and continues past this chunk.

Common value patterns are meaningful generated defaults rather than code constants. There are 744 zero defaults, commonly for disabled overrides/status/counter paths; recurring nonzero values include `0x00000080`, `0x00000001`, `0x000001af`, `0x000001b6`, `0x0000080e`, `0x00000800`, and `0x0000ffff`, especially in table-programming and mask-like entries.

## Control Flow

There is no runtime control flow in this chunk. Including this header only exposes macro constants to later C preprocessing and compilation.

The indirect consuming flow is:

1. NBIO/Vega10 code includes `nbio_6_1_default.h` with the matching NBIO 6.1 offset, shift/mask, and SMN headers.
2. Driver code or generated initialization tables may refer to `*_DEFAULT` macros when comparing against hardware reset values or constructing register programming sequences.
3. The actual MMIO/SMN read-modify-write behavior is implemented elsewhere, usually through AMDGPU register helpers and the matching `mm*`/`smn*` offset macros.

Within the visible tree, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` includes it as part of a Vega10 register include aggregation. A repository search found no direct out-of-header references to the sampled chunk macros, so this chunk appears to be a generated public default-value surface that may be used by token-pasting or external/generated consumers rather than handwritten references to individual constants.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes. Its constants represent reset/default state for NBIO 6.1 PCIe/PHY-related hardware blocks.

State represented by the macros includes:

- Lane 3 TX/RX power-state defaults and power-up timing.
- Lane 3 RX VCO calibration, CDR, DPLL, adaptation, slicer, DFE, and statistics defaults.
- Digital-to-analog and analog-to-digital override/input/output defaults for lane 3 and generic `LANEX`.
- Common memory/table entries for `RAWCMN` and wildcard `RAWCMNX` blocks.
- Per-raw-lane PCS/FSM/AON/IRQ/PMA/TX/RX defaults for raw lanes 0-3.
- Supervisor/common PHY PLL, reference clock, RTUNE, switch, analog, and status defaults.

Bad constants in this header do not alter software state directly, but any consumer that programs hardware from these values would alter PCIe PHY link training, power management, analog calibration, status collection, interrupt behavior, or PLL/RTUNE behavior.

## Dependencies

- This header is protected by the include guard opened at the top of `nbio_6_1_default.h`; the guard and license are outside this requested range.
- The matching generated headers are `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`, and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes the default, offset, shift/mask, and SMN headers while implementing NBIO v6.1 operations such as HDP remap, revision ID readout, memory aperture enablement, doorbell ranges, interrupt control, and clock gating.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` aggregates this NBIO default header with THM, MP, and GC register headers for Vega10 powerplay code.
- The generated names depend on AMD register database naming conventions. Consumers may use exact macro names, prefix families, or token-pasting patterns, so suffix order and prefixes such as `smn`, `DEFAULT`, `RAWCMN`, `RAWCMNX`, `LANE3`, and `LANEX` are part of the API.

## Risks And Invariants

- The main invariant is exact generated-register-default fidelity. Changing a numeric literal can silently change hardware initialization or validation behavior if a consumer uses that macro.
- Macro names are ABI-like for the source tree. Renaming a macro, changing instance `X4_0`, lane number, bank number, row number, or `_DEFAULT` suffix can break token-pasting consumers even when the value is unchanged.
- The chunk begins after the first lane 3 ASIC override defaults. A chunk-local reader cannot treat the visible lane 3 group as complete without consulting lines 5815-5831.
- `RAWCMN_DIG_MEM_CMN*` and `RAWCMNX_DIG_MEM_CMN*` entries are dense generated tables. Missing, reordered, or duplicated `B<n>_R<n>` names can be hard to detect through compilation alone if consumers reference only selected entries.
- Repeated values are expected. Zero defaults, `0x80`, `0xffff`, and short table opcodes/addresses recur heavily; duplicate-value checks are not useful without register-database context.
- Concrete lane defaults (`RAWLANE0`-`RAWLANE3`) and generic lane defaults (`LANEX`) coexist. Treating `LANEX` as an instance rather than a wildcard/default template may cause incorrect conclusions in merged analysis.
- The line range ends mid-`RAWCMNX_DIG_MEM_CMN4`, so bank-completeness checks must account for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines 1-5831 contain the include guard, early NBIO/PCIe defaults, the start of `DWC_E12MP_PHY_X4_NS_X4_0`, lanes before lane 3, and the first lane 3 ASIC override defaults immediately before this chunk.
- Lines 8642-11465 continue `RAWCMNX_DIG_MEM_CMN4` after `B5_R16`, then cover later wildcard common-memory entries and the next major portion of this generated default header.
- Later chunks repeat the same generated DWC E12MP PHY pattern for `X4_1`, `X4_2`, and `X4_3`; cross-instance consistency cannot be fully checked from this chunk alone.
- Field-level meanings for the hex literals require the matching `nbio_6_1_sh_mask.h` definitions and/or the original AMD register database; this chunk only provides default values.
- Runtime use of these defaults is not visible in this chunk. The actual hardware access paths are in NBIO, PCIe, powerplay, and generated initialization consumers outside the requested range.
