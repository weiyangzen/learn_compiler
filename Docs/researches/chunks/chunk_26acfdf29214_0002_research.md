# Chunk Research: chunk_26acfdf29214_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`
Line range: 4519-5838

## Scope

This chunk is the final portion of `smu_7_1_2_sh_mask.h`. It contains preprocessor `#define` constants for SMU 7.1.2 register bit masks and bit shifts, then closes the include guard with `#endif /* SMU_7_1_2_SH_MASK_H */` at line 5838. There are no functions, structs, inline helpers, control statements, or runtime data objects in this range.

The exported API surface is the set of macro names of the form:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These macros are intended to pair with register address definitions from the corresponding offset/header files and with AMDGPU register access helpers elsewhere in the driver.

## Macro Families and Register Coverage

The chunk begins in the middle of the thermal-monitor macro block. Lines 4519-4582 finish `THM_TMON1_RDIL5_DATA` through `THM_TMON1_RDIL15_DATA`, with bitfields for `Z`, `VALID`, and `TEMP` where visible. Because the range starts at line 4519, `THM_TMON1_RDIL5_DATA__Z_MASK` and `THM_TMON1_RDIL5_DATA__Z__SHIFT` are cross-chunk definitions immediately before this chunk.

Lines 4583-4678 define `THM_TMON1_RDIR0_DATA` through `THM_TMON1_RDIR15_DATA`. Each RDIR data register follows the same `Z`/`VALID`/`TEMP` layout:

- `Z`: mask `0x7ff`, shift `0x0`
- `VALID`: mask `0x800`, shift `0xb`
- `TEMP`: mask `0xfff000`, shift `0xc`

Lines 4679-4706 add internal temperature monitor data, debug, and status fields:

- `THM_TMON0_INT_DATA` and `THM_TMON1_INT_DATA` reuse the `Z`/`VALID`/`TEMP` layout.
- `THM_TMON0_DEBUG` and `THM_TMON1_DEBUG` expose `DEBUG_RDI` and `DEBUG_Z`.
- `THM_TMON0_STATUS` and `THM_TMON1_STATUS` expose `CURRENT_RDI` and `MEAS_DONE`.

Lines 4707-4786 describe general power-management and profile-index control:

- `GENERAL_PWRMGT` includes global/static PM enables, thermal-protection control, low-voltage ACPI bits, voltage power management, GPU counter state bits, ACPI D3 VID, dynamic spread spectrum enable, and spare fields.
- `CNB_PWRMGT_CNTL` covers GNB slow mode, force NB power state, DPM enable, and spare bits.
- `SCLK_PWRMGT_CNTL` covers SCLK power management off, busy/SCLK counter resets, dynamic light sleep, automatic pulse skip, light sleep counter, and dynamic PM enable.
- `TARGET_AND_CURRENT_PROFILE_INDEX` packs target/current state plus current/target MCLK, SCLK, and LCLK indices.
- `PWR_PCC_CONTROL` and `PWR_PCC_GPIO_SELECT` expose PCC polarity and a full-width GPIO select field.

Lines 4787-5282 define eight nearly identical frequency-transition voting registers, `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`. Each register provides one-bit enable fields for blocks voting on frequency throttling, including `BIF`, `HDP`, `ROM`, `IH_SEM`, `PDMA`, `DRM`, `IDCT`, `ACP`, `SDMA`, `UVD`, `VCE`, `DC_AZ`, `SAM`, `AVP`, `GRBM_0` through `GRBM_15`, and `RLC`. Each field has a mask and shift pair. The last bit used is `RLC_FREQ_THROTTLING_VOTE_EN` at shift `0x1e`; bit 31 is not represented in these macros.

Lines 5283-5312 define PLL/static-screen/display-gap/ACPI clock controls:

- `PLL_TEST_CNTL` exposes test source/reference selects, reference test count, reset, and test count.
- `CG_STATIC_SCREEN_PARAMETER` provides a static screen threshold and threshold unit.
- `CG_DISPLAY_GAP_CNTL` and `CG_DISPLAY_GAP_CNTL2` provide display gap, VBI timer count/unit/disable, display gap memory-change behavior, and VBI prediction.
- `CG_ACPI_CNTL` defines SCLK ACPI divider and SCLK change skip fields.

Lines 5313-5480 cover SCLK and LCLK deep-sleep controls:

- `SCLK_DEEP_SLEEP_CNTL` defines divider, ramp disable, hysteresis, many busy/allow mask bits, fast exit request, entry mode, and `ENABLE_DS`.
- `SCLK_DEEP_SLEEP_CNTL2` defines masks for RLC/HDP/ROM/IH/PDMA/IDCT/SDMA/DC_AZ busy signals, ACP/UVD/VCE/SAM related status, `RLC_SMU_GFXCLK_OFF`, shallow divider, and in/out cushion.
- `SCLK_DEEP_SLEEP_CNTL3` maps `GRBM_0_SMU_BUSY` through `GRBM_15_SMU_BUSY`.
- `SCLK_DEEP_SLEEP_MISC_CNTL` defines DPM and OCP deep-sleep/shallow-sleep divider controls plus OCP enable.
- `LCLK_DEEP_SLEEP_CNTL` defines divider, ramp disable, hysteresis, reserved bits, and `ENABLE_DS`.
- `LCLK_DEEP_SLEEP_CNTL2` defines LCLK deep-sleep mask bits for RFE/BIF/SMU/PCIe idle, L1/L2 IMU idle signals, wake request/ack masks, DMA active, `RLC_SMU_GFXCLK_OFF`, and reserved high bits.

Lines 5481-5594 define additional profile, ULV, clock-stretch, display timer, and VDDGFX idle fields:

- `TARGET_AND_CURRENT_PROFILE_INDEX_1` packs current/target voltage and PCIe indices for `VDDCI`, `MVDD`, `VDDC`, and `PCIE`.
- `CG_ULV_PARAMETER` exposes ULV threshold and threshold unit.
- `SCLK_MIN_DIV` exposes fractional and integer divider values.
- `PWR_CKS_ENABLE` and `PWR_CKS_CNTL` define clock-stretch enable/reset/static-enable plus bypass, PCC enable, temperature compensation, stretch amount, sample size, wait cycles, low-frequency behavior, LDO reference/ready count, and debug bus select.
- `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER_DEBUG`, `PWR_DISP_TIMER2_CONTROL`, `PWR_DISP_TIMER2_DEBUG`, and `PWR_DISP_TIMER_CONTROL2` define display timer interrupt count, enable/disable/mask/status-ack/type/mode, debug run/status fields, and pulse width.
- `VDDGFX_IDLE_PARAMETER`, `VDDGFX_IDLE_CONTROL`, and `VDDGFX_IDLE_EXIT` define VDDGFX idle thresholds, enable/detect/force-exit/state bits, and a BIF exit request bit.

Lines 5595-5654 cover LCAC monitor/control registers:

- `LCAC_MC0_CNTL` through `LCAC_MC3_CNTL` each expose enable, threshold, block ID, and signal ID.
- `LCAC_MC0_OVR_SEL` through `LCAC_MC3_OVR_SEL` and matching `OVR_VAL` registers expose full-width override select/value fields.
- `LCAC_CPL_CNTL`, `LCAC_CPL_OVR_SEL`, and `LCAC_CPL_OVR_VAL` repeat the enable/threshold/block/signal and full-width override shape for CPL.

Lines 5655-5836 define ROM and page-mirror fields, ending with current power-gating status bits:

- `ROM_SMC_IND_INDEX` and `ROM_SMC_IND_DATA` are full-width indirect address/data fields.
- `ROM_CNTL` defines serial clock overwrite, ROM clock gating, CSB-to-SCK setup/hold timing, and SCK prescalers for reference and crystal clocks.
- `PAGE_MIRROR_CNTL` defines base address, invalidate, enable, and usage fields.
- `ROM_STATUS` exposes `ROM_BUSY`.
- `CGTT_ROM_CLK_CTRL0` defines ROM clock-gating delay, hysteresis, and soft overrides.
- `ROM_INDEX`, `ROM_DATA`, and `ROM_START` define ROM access index/data/start fields.
- `ROM_SW_CNTL`, `ROM_SW_STATUS`, and `ROM_SW_COMMAND` define software ROM command sizing, return-data enable, completion status, instruction, and address fields.
- `ROM_SW_DATA_1` through `ROM_SW_DATA_64` define full-width data payload registers.
- `CURRENT_PG_STATUS` exposes `VCE_PG_STATUS` and `UVD_PG_STATUS` masks. These two masks do not have matching `__SHIFT` macros in this chunk.

## Control Flow

There is no executable control flow. The only preprocessing control visible is the terminating `#endif`, which closes the file-level include guard opened earlier in the header. All operational behavior is external: C source files include this header, combine these masks/shifts with register values, and perform register reads, writes, or read-modify-write sequences.

The effective usage pattern is:

1. Read or prepare a 32-bit SMU register value.
2. Clear or extract a field with `<REGISTER>__<FIELD>_MASK`.
3. Shift field values with `<REGISTER>__<FIELD>__SHIFT`.
4. Write the updated register value through AMDGPU/SMU register access code.

## State

The chunk defines no C storage and mutates no runtime state by itself. It describes hardware state layouts for SMU, clock/power management, thermal monitor, display timer, LCAC, ROM, and power-gating registers. Runtime state changes occur only when other code uses these constants to access MMIO/SMU registers.

Important state encoded by the macros includes:

- Thermal monitor samples and validity flags.
- Global power-management enable/disable and thermal protection bits.
- DPM/profile index state for clocks, voltages, and PCIe.
- Frequency throttling votes per functional block.
- SCLK/LCLK deep-sleep entry conditions and busy masks.
- ULV, VDDGFX idle, clock-stretch, and display timer control.
- ROM software command state and payload registers.
- VCE/UVD current power-gating status bits.

## Dependencies

This header depends only on the C preprocessor. It has no includes in this chunk and no type dependencies here.

Consumers depend on naming consistency between this mask header and companion ASIC register headers that provide the register addresses for the same `SMU_7_1_2` block. The field constants are also implicitly dependent on AMDGPU register helper conventions that expect mask/shift pairs for packing and extracting bitfields.

The hardware dependency is strong: every numeric mask and shift must match the SMU 7.1.2 register specification. The macros are part of a hardware ABI between the kernel driver and the GPU/SMU register map.

## Risks and Correctness Notes

- Off-by-one or wrong-width masks in this file can silently program the wrong hardware bits, affecting power management, thermal readings, deep-sleep entry, ROM access, or power-gating status.
- The chunk starts mid-register for `THM_TMON1_RDIL5_DATA`; its `VALID` and `TEMP` macros are present here but its `Z` macros are just before the requested range.
- Several field names include a doubled `MASK_MASK` pattern, such as `SCLK_DEEP_SLEEP_CNTL__SCLK_RUNNING_MASK_MASK`. This appears intentional because the hardware field name itself ends in `_MASK`; consumers must use the exact generated macro spelling.
- `PWR_CKS_ENABLE__masterReset_*`, `PWR_CKS_ENABLE__staticEnable_*`, and `PWR_CKS_CNTL__CKS_PCCEnable_*` use mixed-case field names unlike most all-caps macros. Renaming for style would break generated-header compatibility.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK` lack visible `__SHIFT` definitions. Consumers may rely only on mask tests, or the shift definitions may be absent from the generated source.
- The repeated `CG_FREQ_TRAN_VOTING_0` through `_7` and `ROM_SW_DATA_1` through `_64` blocks are mechanically patterned. Manual edits in these ranges are high risk because a single inconsistent mask/shift can be hard to notice during review.

## Unresolved Cross-Chunk References

- The opening include guard and file-level provenance/comments are outside this chunk.
- Register address definitions are outside this file or earlier/later companion headers; this chunk only defines field masks and shifts.
- Earlier chunks define the beginning of the `THM_TMON1_RDIL*` series and the missing `THM_TMON1_RDIL5_DATA__Z_*` pair.
- Any actual code that interprets `CURRENT_PG_STATUS`, ROM software commands, LCAC monitor fields, or deep-sleep masks is outside this chunk and must be researched in AMDGPU/SMU source files that include this header.
