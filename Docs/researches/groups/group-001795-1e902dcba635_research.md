## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.h`
Defines the RV7xx dynamic power management data model and the chip-family-facing function surface. It collects clock register snapshots (`rv770_clock_registers`, `rv730_clock_registers`, `r7xx_clock_registers`), voltage table entries (`vddc_table_entry`), runtime power-management state (`rv7xx_power_info`), and per-power-state/per-level descriptions (`rv7xx_pl`, `rv7xx_ps`).

Important symbols/configuration:
- `rv7xx_power_info` is the central per-device state blob: feature flags (`mem_gddr5`, `pcie_gen2`, `voltage_control`, `dynamic_ss`, `thermal_protection`, `ulps`, etc.), cached register values, voltage masks/tables, thresholds, tuning knobs, SMC offsets, and an embedded `RV770_SMC_STATETABLE`.
- Defaults/macros such as `RV770_RLP_DFLT`, `RV770_VRC_DFLT`, `RV770_DEFAULT_VCLK_FREQ`, `RV770_DEFAULT_DCLK_FREQ` encode firmware/programming defaults that other code will push into hardware/SMC state.
- Prototypes are grouped by ASIC family (`rv730_*`, `rv740_*`, `rv770_*`, `r7xx_*`) and span SCLK/MCLK population, ACPI/boot state population, DPM lifecycle, voltage/thermal/PCIe controls, firmware upload, and SMC interaction.

Dependencies and integration role:
- Includes `radeon.h` for core driver types/enums (`struct radeon_device`, `struct radeon_ps`, PCIe/DPM enums).
- Includes `rv770_smc.h` because host-side DPM state embeds SMC table/layout types.
- Serves as the bridge between Radeon power-state policy and the SMC firmware-facing structures/functions.

Risks and study notes:
- `MAX_NO_VREG_STEPS` is defined here and also in `rv770_smc.h`; duplicated size constants can drift.
- Several comments mention broader family applicability (`eg+ only`, `si+ only`) even though this header is RV7xx-focused; verify call sites before assuming field use on all chips.
- The split between `high/medium/low` performance levels and the embedded SMC table is key to understanding later population/programming code.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.c`
Implements low-level SMC SRAM access, interrupt-vector programming, SMC start/stop/reset/clock control, host-to-SMC messaging, and microcode loading for multiple Radeon families.

Important symbols/configuration:
- Per-family interrupt vector tables (`rv770_smc_int_vectors`, `rv730_smc_int_vectors`, … `cayman_smc_int_vectors`) are static byte arrays written into SMC interrupt vector registers.
- `rv770_set_smc_sram_address()` enforces 4-byte alignment and a caller-supplied SRAM limit before programming `SMC_SRAM_ADDR`.
- `rv770_copy_bytes_to_smc()` writes firmware/state bytes into SMC SRAM under `rdev->smc_idx_lock`; it converts host bytes into big-endian SMC dwords and does read-modify-write for tail bytes.
- `rv770_program_interrupt_vectors()` skips any vector bytes before `FIRST_SMC_INT_VECT_REG` and writes aligned dwords into `SMC_ISR_FFD8_FFDB + i`.
- `rv770_send_msg_to_smc()` polls `SMC_MSG` for a response using `rdev->usec_timeout`; `rv770_wait_for_smc_inactive()` polls `SMC_STOP_MODE`.
- `rv770_load_smc_ucode()` selects family-specific ucode/vector start addresses and sizes, clears SRAM, copies `rdev->smc_fw->data`, and programs interrupt vectors.

Dependencies and integration role:
- Includes Linux firmware support plus Radeon core headers, register definitions (`rv770d.h`), SMC layout/API (`rv770_smc.h`), AtomBIOS support, and `radeon_ucode.h` for family-specific firmware placement constants.
- Relies on register access macros (`RREG32`, `WREG32`, `WREG32_P`), `spin_lock_irqsave`, `udelay`, `DRM_ERROR`, and the `radeon_device` fields `smc_fw`, `family`, `smc_idx_lock`, and `usec_timeout`.
- This is the loader/control layer beneath higher-level DPM code declared in `rv770_dpm.h`.

Risks and study notes:
- Byte order matters: SRAM writes and vector programming explicitly treat SMC memory as big-endian.
- `rv770_wait_for_smc_inactive()` always returns `PPSMC_Result_OK` if the SMC is running, even if the poll loop times out; callers do not get a timeout/failure signal here.
- `rv770_load_smc_ucode()` calls `BUG()` on an unknown ASIC after logging; that is a hard failure path.
- Boundary checking is strict but caller-driven via `limit`; understanding the source of each limit is important when tracing SRAM layout safety.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_smc.h`
Defines the packed ABI/layout shared between the host driver and RV7xx SMC firmware, plus the public SMC helper prototypes used by the rest of the Radeon DPM code.

Important symbols/configuration:
- `#pragma pack(push, 1)` makes all table/level structures byte-packed, which is critical for SRAM layout compatibility.
- `RV770_SMC_TABLE_ADDRESS` and `RV770_SMC_SOFT_REGISTERS_START` identify fixed firmware-visible memory regions.
- Clock/value structs: `RV770_SMC_SCLK_VALUE`, `RV770_SMC_MCLK_VALUE`, `RV730_SMC_MCLK_VALUE`, `RV770_SMC_VOLTAGE_VALUE`.
- Union `RV7XX_SMC_MCLK_VALUE` allows one performance-level layout to cover RV770 and RV730 memory-clock programming variants.
- `RV770_SMC_HW_PERFORMANCE_LEVEL` and `RV770_SMC_SWSTATE` define the per-level/per-state payload sent to firmware.
- `RV770_SMC_STATETABLE` is the top-level firmware state table: thermal/system flags, SMIO voltage tables, voltage masks, and four software states (`initialState`, `ACPIState`, `driverState`, `ULVState`).
- Soft-register offsets such as `RV770_SMC_SOFT_REGISTER_seq_index` and `RV770_SMC_SOFT_REGISTER_uvd_enabled` are named offsets relative to the soft-register base.

Dependencies and integration role:
- Includes `ppsmc.h` for message/result types.
- Function declarations take `struct radeon_device *` and are implemented in `rv770_smc.c`.
- Included by `rv770_dpm.h`, so these packed structs become part of the higher-level DPM assembly path.

Risks and study notes:
- This file is ABI-sensitive: field order, packing, and fixed-width integer sizes must match firmware expectations exactly.
- `MAX_NO_VREG_STEPS` is duplicated here and in `rv770_dpm.h`; any mismatch would corrupt table interpretation.
- The anonymous union in `RV770_SMC_HW_PERFORMANCE_LEVEL` (`seqValue`/`ACIndex`) shows one byte has context-dependent meaning; study call sites to see when each interpretation applies.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770d.h`
Large register-definition header for RV770-class hardware. It provides MMIO addresses and bitfield macros for clocks, power management, SMC control, PCIe, memory controller, VM, DMA, UVD, HDMI/audio, and graphics blocks.

Important symbols/configuration:
- SMC/PM control registers used directly by `rv770_smc.c`: `SMC_SRAM_ADDR`, `SMC_SRAM_DATA`, `SMC_IO`, `SMC_MSG`, `SMC_ISR_FFD8_FFDB`, with associated masks/shifts like `SMC_RST_N`, `SMC_CLK_EN`, `HOST_SMC_RESP_MASK`.
- Core clock/power registers: `CG_SPLL_*`, `MPLL_*`, `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `MCLK_PWRMGT_CNTL`, `DLL_CNTL`, `CG_DISPLAY_GAP_CNTL`, spread-spectrum registers, and many DPM tuning registers (`CG_BSP`, `CG_AT`, `CG_GIT`, `CG_SSP`).
- Memory and topology-related definitions: `MC_SEQ_MISC0`, `MC_ARB_SQM_RATIO`, `MC_ARB_RFSH_RATE`, `MC_ARB_RAMCFG`, `MC_SHARED_CHMAP`.
- Broader device support: CP, VM, DMA packet macros, UVD, HDMI/AFMT audio, PCIe indirect/port registers.

Dependencies and integration role:
- Pure macro header; included by implementation files to avoid hard-coded register numbers and bit shifts.
- Central to any code that programs clocks, talks to the SMC, configures memory timing, or manipulates PCIe/power features on this ASIC family.

Risks and study notes:
- This header spans many subsystems, so name collisions and misuse of similar-looking fields are easy; exact block/register context matters.
- Several macros encode bit placement without masking inputs; callers must pass already-range-valid values.
- For SMC/DPM research, focus first on the `SMC_*`, `CG_*`, `MPLL_*`, `GENERAL_PWRMGT`, and PCIe speed-control definitions, since those are the most directly tied to the other three files.
