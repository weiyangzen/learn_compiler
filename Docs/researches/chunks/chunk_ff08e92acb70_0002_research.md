# Chunk Research: chunk_ff08e92acb70_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`
Line range: 4585-5648

## Scope

This chunk is the final segment of a generated AMD SMU 7.1.0 ASIC register shift/mask header. It contains only C preprocessor `#define` constants for hardware register bitfields. There are no functions, structs, enums, storage definitions, inline helpers, or runtime statements in this range.

The range starts in the middle of `GENERAL_PWRMGT` bitfield definitions, covers SMU power-management, clock-gating, deep-sleep, LCAC, and ROM-access register masks, then closes the file include guard at line 5648.

## APIs And Exported Surface

- The exported API is the macro namespace itself. Each field is represented as a pair of constants: a bit mask ending in `_MASK` and a bit offset ending in `__SHIFT`.
- Consumers use these macros to compose, isolate, or decode SMU 7.1.0 register fields. This header supplies field layout only; register addresses are expected from the matching SMU 7.1.0 offset header.
- Power-management prefixes visible here include `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, `SCLK_PWRMGT_CNTL`, `TARGET_AND_CURRENT_PROFILE_INDEX`, `TARGET_AND_CURRENT_PROFILE_INDEX_1`, `CG_ULV_PARAMETER`, and `SCLK_MIN_DIV`.
- Clock-gating and transition-voting prefixes include `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`, `PLL_TEST_CNTL`, `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, `CG_DISPLAY_GAP_CNTL2`, `CG_ACPI_CNTL`, and `CGTT_ROM_CLK_CTRL0`.
- Deep-sleep prefixes include `SCLK_DEEP_SLEEP_CNTL`, `SCLK_DEEP_SLEEP_CNTL2`, `SCLK_DEEP_SLEEP_CNTL3`, `SCLK_DEEP_SLEEP_MISC_CNTL`, `LCLK_DEEP_SLEEP_CNTL`, and `LCLK_DEEP_SLEEP_CNTL2`.
- LCAC prefixes include repeated counter/control families for `LCAC_SX0`, `LCAC_MC0` through `LCAC_MC3`, and `LCAC_CPL`, each with control, override select, and override value fields.
- ROM access prefixes include `ROM_SMC_IND_INDEX`, `ROM_SMC_IND_DATA`, `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.

## Register Families In This Chunk

- Lines 4585-4600 finish `GENERAL_PWRMGT` with GPU counter clock/off/interface-off controls, ACPI D3 voltage ID bits, dynamic spread-spectrum enable, and spare fields. Earlier fields for this register are outside the chunk.
- Lines 4601-4660 define `CNB_PWRMGT_CNTL` and `SCLK_PWRMGT_CNTL` fields controlling northbridge slow modes, DPM enable, SCLK power-management disable/low-power modes, graphics clock force/request/off bits, dynamic light sleep, DPM dynamic power-down, voltage update, forced PM interrupts, and graphics voltage-change controls.
- Lines 4661-4676 and 5371-5386 expose current/target profile indexes for performance states and clocks: target/current state, MCLK/SCLK/LCLK indexes, then VDDCI/MVDD/VDDC/PCIE indexes.
- Lines 4677-5172 define eight mechanically repeated `CG_FREQ_TRAN_VOTING_N` registers. Each instance exposes one-bit frequency-throttling vote enables for BIF, HDP, ROM, IH semaphore, PDMA, DRM, IDCT, ACP, SDMA, UVD, VCE, DC/AZ, SAM, AVP, GRBM 0-15, and RLC.
- Lines 5173-5202 cover PLL test controls, static-screen threshold parameters, display-gap and VBI timing/prediction controls, and ACPI SCLK divider/change-skip fields.
- Lines 5203-5314 define SCLK deep-sleep controls: divider, ramp, hysteresis, busy/allow masks for multiple blocks, deep-sleep enable, shallow divider, in/out cushion, GRBM 0-15 SMU busy masks, and DPM/OCP deep-sleep or shallow-sleep divider fields.
- Lines 5315-5370 define LCLK deep-sleep controls: divider, ramp, hysteresis, enable, PCIe/L1/L2/ORB idle masks, wake/ack masks, DMA active, SMU/SCLK/RLC-related masks, and reserved upper bits.
- Lines 5387-5394 provide ultra-low-voltage threshold/unit fields and the minimum SCLK fractional/integer divider fields.
- Lines 5395-5466 define LCAC counter/control blocks. `SX0`, `MC0`-`MC3`, and `CPL` each have enable, threshold, block ID, signal ID, full-register override select, and full-register override value fields.
- Lines 5467-5646 define ROM and ROM software-command access fields: indirect SMC address/data, ROM clocking/timing controls, page mirror controls, busy/done status, index/data/start registers, command/data sizes, return-data enable, command instruction/address, and 64 full-width software data registers.
- Line 5648 closes `SMU_7_1_0_SH_MASK_H`.

## Control Flow

There is no runtime control flow. The only behavior is compile-time macro substitution by the C preprocessor.

The visible ordering is generated register order. Related register families are grouped by prefix, and repeated blocks have identical field layouts with only the register instance suffix changing, such as `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7` or `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.

## State And Data Effects

- This chunk defines no state and performs no I/O by itself.
- The constants describe hardware state layout for SMU-controlled power, clocks, voltage profile indexes, deep sleep, LCAC activity counters, and ROM command/data windows.
- Single-bit fields generally represent enable, force, request, busy-mask, status, or mode flags. Examples include SCLK/graphics-clock force controls, DPM enables, deep-sleep enables, ROM busy/done bits, clock-gating enable, and LCAC enable bits.
- Multi-bit fields describe indexes, counters, thresholds, dividers, hysteresis values, timing values, command/data sizes, and address ranges.
- Several fields intentionally cover the full 32-bit register, notably LCAC override select/value registers, ROM SMC indirect data, ROM data, and every `ROM_SW_DATA_N` register.

## Dependencies

- The chunk depends only on the C preprocessor syntactically, but its semantic correctness depends on the SMU 7.1.0 hardware register specification or generator.
- Actual register access requires matching address definitions from the corresponding SMU 7.1.0 offset header; this `_sh_mask.h` file does not identify MMIO addresses.
- Downstream AMDGPU code must combine these constants with register read/write helpers and the usual mask/shift operations.
- The repeated macro naming convention is part of AMD's generated ASIC register API. Tools or code that pattern-match `__SHIFT` and `_MASK` names rely on these names remaining stable.

## Risks And Failure Modes

- Manual edits are high risk. A wrong mask or shift can silently program the wrong hardware bits, especially in power, voltage, deep-sleep, or ROM-command paths.
- The range starts mid-register at `GENERAL_PWRMGT`; a per-file or per-register analysis needs the preceding chunk for the lower-order `GENERAL_PWRMGT` fields.
- Many field names contain `MASK` as part of the hardware field name, then also use the generated `_MASK` suffix, producing identifiers such as `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`. Consumers must distinguish the hardware field name from the generated mask suffix.
- Repeated vote registers and ROM data registers are easy to mis-index. Accidentally using `CG_FREQ_TRAN_VOTING_5` instead of `_6`, or `ROM_SW_DATA_31` instead of `_32`, would compile cleanly but target the wrong register field.
- Reserved and spare fields are exposed as masks. Driver code should avoid treating them as normal programmable policy bits unless the hardware specification explicitly permits it.
- Access semantics are not encoded. The macros do not say whether a field is read-only, write-one-to-clear, sticky, destructive-on-read, or requires sequencing with firmware/SMU state.
- ROM command/data fields are especially sequencing-sensitive in likely consumers: command size, return-data enable, command address, data windows, and done/busy status must be coordinated outside this header.

## Unresolved Cross-Chunk References

- Lines before 4585 are needed to complete `GENERAL_PWRMGT` and to understand the immediately preceding thermal-monitoring register family.
- The matching register offsets are outside this chunk, likely in the companion SMU 7.1.0 offset header.
- Include guard opening, file provenance, generator comments, and earlier macro families are outside this chunk.
- Higher-level call sites that use these masks for DPM, clock-gating, deep sleep, LCAC, and ROM access are outside this header. This segment only exposes bitfield constants.
- The file ends in this chunk at line 5648, so there are no later source lines for additional register definitions after `ROM_SW_DATA_64`.
