# Chunk Research: chunk_d5f8c18b6f85_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 1-2453

## Scope and Role

This chunk is the opening section of a generated AMD DCN 3.0.0 register shift/mask header. It starts with the MIT SPDX marker and the `_dcn_3_0_0_SH_MASK_HEADER` include guard, then defines `#define` constants for hardware register bit positions and bit masks.

The visible range is declarative only: it contains no C functions, structs, enums, variables, or executable control flow. Its API surface is the macro namespace consumed by AMDGPU/DC display code when packing and unpacking register fields. Each register field normally has a paired `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro.

The chunk covers these address blocks:

- Lines 6-360: `dce_dc_mmhubbub_vga_dispdec`
- Lines 361-1198: `dce_dc_dccg_dccg_dispdec`
- Lines 1199-1222: `dce_dc_dccg_dccg_dfs_dispdec`
- Lines 1223-1359: `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`
- Lines 1360-1613: `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`, plus RBBMIF timeout/status masks
- Lines 1614-2067: `dce_dc_dmu_dc_pg_dispdec`
- Lines 2068-2204: `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`
- Lines 2205-2259: `dce_dc_dmu_dmu_misc_dispdec`
- Lines 2260-2453: beginning of `dce_dc_dmu_dmcu_dispdec`

## Visible APIs

- The file-level API begins with `_dcn_3_0_0_SH_MASK_HEADER`, preventing duplicate macro definitions during multi-header inclusion. The matching `#endif` is outside this chunk.
- The primary macro API is `<REG>__<FIELD>__SHIFT`, holding the least-significant bit index for a hardware field.
- The paired mask API is `<REG>__<FIELD>_MASK`, holding the unshifted 32-bit or 8-bit bitmask for that field as a hexadecimal literal with `L` suffix.
- Full-width fields use masks such as `0xFFFFFFFFL`, for example `VGA_MEMORY_BASE_ADDRESS__VGA_MEMORY_BASE_ADDRESS_MASK`, DTO phase/modulo fields, perfmon low counters, DCCG current counters, DMCU checksum/data registers, and RBBMIF status words.
- Repeated instance APIs are encoded in the macro names rather than arrays: `D1VGA_CONTROL` through `D6VGA_CONTROL`, `OTG0_*` through `OTG5_*`, `DP_DTO0_*` through `DP_DTO5_*`, `DPPCLK0_DTO_PARAM` through `DPPCLK5_DTO_PARAM`, `SYMCLKA_*` through `SYMCLKF/G_*`, `DC_PERFMON0/1/2_*`, and `DOMAIN0/1/.../21_*`.
- Some status and clear APIs intentionally alias the same bit, such as `DCCG_VSYNC_CNT_INT_CTRL__..._INTERRUPT` and `..._INTERRUPT_CLEAR`, `DMCU_SS_INTERRUPT_CNTL_STATUS__..._INT_OCCURRED` and `..._INT_CLEAR`, and the visible part of `DMCU_INTERRUPT_STATUS__..._INT_OCCURRED` and `..._INT_CLEAR`.

## Register Groups and Hardware Surface

- VGA/MMHUB masks include memory page address registers, render control, sequencer reset behavior, mode control, pitch/height selection, low/high memory base address fields, dispbuf surface addresses, HDP/cache controls, per-display VGA controls for D1-D6, VGA status/interrupt/clear registers, legacy VGA indexed/data registers, DAC registers, and VGA source selection.
- DCCG masks cover PHY PLL pixel-clock resynchronization for PHYPLL A-F, DP DTO DBUF enables, DSC clock DTO parameters, reference-clock and DP reference-clock controls, display/SoC/reference/symbol clock gate timing, display clock frequency ramp control, deep-sleep/GTC DTO control, DCE version fields, DCCG perfmon source enables, DCCG clock gate disable controls, OTG pixel-rate source and DTO controls for OTG0-OTG5, DPP clock DTO parameters and enables, audio DTO source/phase/module registers, VSYNC latch/count/interrupt controls, symbol clock force-disable controls, PHY symbol clock force controls, HDMI character clock control, and DCCG soft reset bits.
- The small DFS block contains `DENTIST_DISPCLK_CNTL`, with display-clock write/max-divider fields and change-done/status fields.
- DC perfmon blocks 0, 1, and 2 expose a repeated register model: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- RBBMIF masks define timeout delay/request-hold fields, decoded timeout-client status words, timeout interrupt address/op/read-write/ack/mask fields, per-client timeout disable bits for clients 0-37, and general RBBMIF status flags.
- DMU power-gating masks define per-domain `PG_CONFIG` and `PG_STATUS` fields for visible domains 0-11 and 16-21, DCPG interrupt status words, DCPG interrupt mask/clear controls split across control registers 1-3, and `DC_IP_REQUEST_CNTL`.
- DMU misc masks include pipe disable, DMU dynamic clock gating and power-optimization controls, memory power control, DMCU/SMU interrupt controls, SMU interrupt routing, and deep-sleep force allowance.
- DMCU masks begin with microcontroller control/status, program and firmware address registers, firmware checksums, ERAM/IRAM host-access controls and data ports, event trigger bits, internal interrupt status, static-screen interrupt status/clear aliases, and the opening shift definitions for `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Consumers impose control flow by including this header alongside register offset definitions and then using the shift/mask constants in register accessor macros or inline helpers.

The implied bitfield operation pattern is:

- Read a register value from MMIO.
- Clear the field with `~MASK`.
- Insert a value with `(value << SHIFT) & MASK`.
- Write the updated register value back, or test status by masking and shifting.

Several visible fields represent hardware state transitions that driver code must order carefully even though this header does not encode sequencing. Examples include DCCG soft reset bits, clock gate disable bits, DTO enable/DB bits, DMU power-gate force/gate bits, interrupt clear bits, and DMCU reset/enable/host memory access bits.

## State

- The chunk itself owns no mutable C state. It defines preprocessor constants only.
- The represented hardware state includes VGA memory/render/cache/interrupt state, DCCG clock routing and DTO state, DCCG and DMU perf counters, RBBMIF timeout/error state, DMU power-gating state, DMU misc control state, and DMCU firmware/RAM/interrupt state.
- State is organized by generated address-block comments and by register comments, not by C data structures. Consumers must know which register offset macro pairs with each mask macro.
- Repeated hardware instances are exposed as separate macro families. There is no type-level guarantee that an OTG, DTO, PHY, DPP clock, perfmon, VGA display, or domain index is matched correctly.
- Status/clear aliasing is visible in multiple interrupt registers. The same bit can be named as both an occurred/status bit and a clear bit, implying write-one-to-clear style behavior in the hardware contract.

## Dependencies

- This header depends on the C preprocessor and on include order rather than on C symbols. It is expected to be included by AMDGPU DC code that also includes the matching DCN 3.0.0 register offset/header files.
- The masks are not useful by themselves without register address macros from companion generated headers, commonly the corresponding offset/header files for `dcn_3_0_0`.
- Runtime access depends on AMD display register accessor infrastructure that accepts register addresses plus field masks/shifts, such as read/modify/write helpers used throughout AMD DC code.
- The semantic meaning of each field depends on the DCN 3.0.0 hardware register specification. This chunk gives bit layout, not legal values, reset values, access mode, side effects, or required programming order.
- The address-block names tie this chunk to AMD display subsystems: MMHUB/VGA, DCCG, DFS, DC perfmon, DMU power gating, DMU misc, and DMCU.

## Risks and Invariants

- Generated macro names are long and highly regular. A one-character mismatch can silently select the wrong field if a nearby macro also exists, especially across numbered instances such as OTG0-OTG5 or DOMAIN0-DOMAIN21.
- Masks and shifts must remain paired. For example, a `_SHIFT` from one register instance combined with a `_MASK` from another similarly named instance may compile but program the wrong bits.
- Several fields occupy high bits, including bit 31 masks such as `0x80000000L`. The `L` suffix relies on platform C integer typing; consumers should avoid signed arithmetic assumptions and should use the existing AMD helper macros.
- Full-width `0xFFFFFFFFL` masks cannot be shifted safely as signed values in generic code. They should be treated as raw register masks.
- Write-one-to-clear aliases create a maintenance hazard: code that treats `*_INT_OCCURRED_MASK` as a normal writable state bit can accidentally clear an interrupt when the hardware interprets writes through the `*_CLEAR` alias.
- Clock, reset, DTO, and power-gating fields can have ordering and timing requirements outside this chunk. The header does not encode waits for status bits such as ramp done, power FSM status, enabled status, or timeout acknowledgements.
- Per-domain power-gating coverage is non-contiguous in this visible chunk: domains 0-11 and 16-21 are present, while domains 12-15 are not defined as `DOMAIN*_PG_CONFIG/STATUS` here. Code should not infer a dense domain register family solely from this slice.
- The chunk ends inside a register definition. Any parser or documentation generator that assumes each register comment is followed by a complete shift/mask set within the chunk will mis-handle `DMCU_INTERRUPT_STATUS`.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closed later in the file.
- `DMCU_INTERRUPT_STATUS` starts at line 2431 and is incomplete at line 2453. The remaining shift entries and all paired mask entries continue in the next chunk.
- Any later `DMCU_INTERRUPT_CONTROL`, DMCU mailbox, ABM, or other DMU/DMCU register groups are outside this range.
- The actual register offsets and address definitions paired with these masks are outside this file or outside this chunk.
- Legal enumerated values for fields such as clock source selects, DTO source selects, perf counter selectors, power FSM status values, and VGA mode fields are not present in this chunk.
- Call sites that use these macros are not visible here, so the report cannot identify which fields are active in current driver paths versus unused generated coverage.
