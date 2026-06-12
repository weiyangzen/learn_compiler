# Chunk Research: chunk_b61ed238f568_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`
Line range: 4614-6087

## Scope

This chunk is the tail of an AMD SMU 7.1.3 register field mask header. It contains only C preprocessor constants: paired `*_MASK` and `*__SHIFT` macros for 32-bit hardware register fields, followed by the closing include guard at line 6087. There are no functions, structs, enums, inline helpers, runtime branches, or data allocations in this chunk.

The range starts in the middle of the `GENERAL_PWRMGT` register definition. The `GENERAL_PWRMGT__STATIC_PM_EN_MASK` macro and earlier `GENERAL_PWRMGT` fields are immediately before the requested range, while this chunk begins with `GENERAL_PWRMGT__STATIC_PM_EN__SHIFT`.

## API Surface

The exported API is a large set of globally visible preprocessor names. Driver code includes this header, usually together with a matching address-definition header, then uses these constants with register read/modify/write helpers such as `RREG32*`, `WREG32*`, and field packing/extraction macros.

Major macro families visible in this chunk:

- `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, and `SCLK_PWRMGT_CNTL`: power-management enable/disable, thermal protection, voltage power management, ACPI low-voltage behavior, GPU counter controls, northbridge slow mode, and SCLK dynamic/light-sleep control fields.
- `TARGET_AND_CURRENT_PROFILE_INDEX` and `_1`: current and target performance-state indexes for state, MCLK, SCLK, LCLK, VDDCI, MVDD, VDDC, and PCIe domains.
- `PWR_PCC_CONTROL` and `PWR_PCC_GPIO_SELECT`: PCC polarity and GPIO-selection fields.
- `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`: repeated frequency-transition throttling vote-enable maps for BIF, HDP, ROM, IH semaphore, PDMA, DRM, IDCT, ACP, SDMA, UVD, VCE, DC/AZ, SAM, AVP, GRBM instances 0-15, and RLC. Each register uses bit positions 0 through 30; bit 31 is not described in this chunk.
- `PLL_TEST_CNTL`, `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, `CG_DISPLAY_GAP_CNTL2`, and `CG_ACPI_CNTL`: PLL test selection/counting, static-screen thresholding, display-gap/VBI timing, VBI prediction, and SCLK ACPI division/skip controls.
- `SCLK_DEEP_SLEEP_CNTL`, `SCLK_DEEP_SLEEP_CNTL2`, `SCLK_DEEP_SLEEP_CNTL3`, `SCLK_DEEP_SLEEP_MISC_CNTL`, `LCLK_DEEP_SLEEP_CNTL`, and `LCLK_DEEP_SLEEP_CNTL2`: deep-sleep dividers, hysteresis, enable bits, and masks for busy/idle/wake signals across SCLK, LCLK, memory controller, BIF, UVD, VCE, RLC, HDP, ROM, PDMA, SDMA, SAM, GRBM, and related blocks.
- `CG_ULV_PARAMETER` and `SCLK_MIN_DIV`: ultra-low-voltage thresholds and SCLK minimum divider fields.
- `PWR_AVFS_SEL`, `PWR_AVFS_CNTL`, and `PWR_AVFS0_CNTL_STATUS` through `PWR_AVFS27_CNTL_STATUS`: AVFS selection/control/status fields, including local MM bus control, PSM scan/gate/reset/enable controls, isolation/reset controls, per-channel output data, TDO, and alarm flags.
- `PWR_CKS_ENABLE` and `PWR_CKS_CNTL`: clock-stretch enable, reset/static enable, droop handling, handshake enables, sample/wait sizing, stretch amount, LDO reference/ready count, and low-frequency behavior controls.
- `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER_DEBUG`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER2_DEBUG`, and `PWR_DISP_TIMER_CONTROL2`: two display-timer interrupt blocks with count, enable/disable/mask/status acknowledge/type/mode, debug state, run value, and pulse width fields.
- `VDDGFX_IDLE_PARAMETER`, `VDDGFX_IDLE_CONTROL`, and `VDDGFX_IDLE_EXIT`: VDDGFX idle thresholds, enable/detect/force-exit/state bits, and BIF exit request.
- `LCAC_MC0` through `LCAC_MC7` and `LCAC_CPL`: LCAC measurement controls, thresholds, block/signal IDs, and full-width override select/value registers.
- `ROM_SMC_IND_INDEX`, `ROM_SMC_IND_DATA`, `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`: ROM indirect addressing/data, ROM clocking/timing, page mirror setup, busy/done status, software command sizing/addressing, and 64 full-width software data registers.
- `GC_CAC_CGTT_CLK_CTRL`, `SE_CAC_CGTT_CLK_CTRL`, `GC_CAC_LKG_AGGR_LOWER`, `GC_CAC_LKG_AGGR_UPPER`, `GC_CAC_WEIGHT_CU_0` through `_7`, `GC_CAC_ACC_CU0` through `_CU15`, and `GC_CAC_OVRD_CU`: graphics/SE CAC clock-gating timing, leakage aggregate halves, CU signal weights, per-CU accumulators, and CU override select/value fields.
- `CURRENT_PG_STATUS` and `PWR_SVI2_STATUS`: VCE/UVD power-gating status masks and SVI2 plane VID fields.

## Control Flow

There is no executable control flow. The only sequencing is textual:

- Each register field is exposed as a mask constant and usually a corresponding shift constant.
- Repeated register families are laid out contiguously, which suggests generation from an ASIC register database rather than hand-written logic.
- The file-level include guard is closed at line 6087, so this chunk also terminates the header.

Downstream control flow emerges only where driver code reads or writes the addressed registers using these constants. For example, usage scans show `GENERAL_PWRMGT__*` masks being consumed by legacy DPM paths and `smu_7_1_3_sh_mask.h` being included by SMU7 common/powerplay/SMU manager modules.

## State Modeled

The chunk models hardware state, not software-owned state. The macros describe bit layout for:

- Global and static power-management enablement.
- Thermal protection, ACPI low-power states, voltage management, spread spectrum, and GPU counter behavior.
- Clock, deep-sleep, idle, display-timer, clock-stretch, and AVFS control/status registers.
- Frequency transition vote enables across multiple IP blocks and GRBM instances.
- ROM access command/data/status registers.
- LCAC and GC CAC power/activity measurement and override registers.
- UVD/VCE power-gating and SVI2 voltage-ID status.

The macros do not store values themselves; they are constants used to interpret or build 32-bit register values.

## Dependencies

Direct in-chunk dependencies are minimal because the file is pure macro definitions. Practical dependencies include:

- Matching SMU 7.1.3 register address definitions, likely in the same generated `asic_reg/smu` family, which provide `mm*` or `ix*` register names for these field masks.
- AMDGPU register access helpers and field manipulation conventions used elsewhere in the driver tree.
- Include ordering that prevents incompatible ASIC-generation mask headers from defining the same unqualified macro names in one translation unit.
- The file-level include guard `SMU_7_1_3_SH_MASK_H`, opened before this chunk and closed at line 6087.

## Risks

- A wrong mask or shift silently targets the wrong hardware bits. The affected areas include power management, clock gating, AVFS, ROM access, and voltage/status reporting, so mistakes can cause instability rather than simple compile errors.
- Many macro names are generic to register names and are not prefixed with the ASIC generation. Including multiple ASIC mask headers in one C file can create macro redefinition conflicts if include guards do not isolate the exact header set.
- The chunk starts mid-register: consumers need the previous chunk for the complete `GENERAL_PWRMGT` field set, including the mask paired with line 4614 and earlier global power-management fields.
- Some field names naturally end in `_MASK`, producing generated macro names such as `SCLK_DEEP_SLEEP_CNTL__SCLK_RUNNING_MASK_MASK`. These are valid but easy to misread in manual changes or scripted parsing.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` are mask-only definitions here with no shift macros, unlike most other fields. That may be intentional for one-bit status flags, but consumers expecting every mask to have a shift need to special-case them.
- Several constants cover the top bit or all 32 bits, such as `0x80000000` and `0xffffffff`. They are common in generated register headers, but call sites must use unsigned-safe operations when combining, complementing, or shifting them.
- Naming style is not uniform: most fields are uppercase, while AVFS fields include mixed-case names such as `AvfsSel`, `MmBusIn`, and `PsmEn`. Case-sensitive tooling should not assume one naming convention.

## Unresolved Cross-Chunk References

- The beginning of `GENERAL_PWRMGT` is in the previous chunk. This chunk includes `GENERAL_PWRMGT__STATIC_PM_EN__SHIFT` but not the paired mask definition immediately before it.
- The include guard opening, generated-file provenance, and any header comments are in earlier chunks.
- Register address macros for these field definitions are outside this chunk and possibly outside this header.
- Semantic meaning for hardware block abbreviations such as `SAM`, `AVP`, `LCAC`, `CAC`, `CPL`, `PCC`, and `CKS` is not defined in this range; interpretation depends on surrounding AMD register documentation and driver usage.
- There is no following source content after line 6087 because this chunk closes the header.
