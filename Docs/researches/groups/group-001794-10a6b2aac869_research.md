## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.c`
- Purpose: RV6xx dynamic power management backend that directly programs hardware power levels, clock stepping tables, voltage/backbias state, PCIe behavior, spread spectrum, and BIOS-derived power states without the RV7xx SMC flow.
- Important symbols: `rv6xx_get_ps()`/`rv6xx_get_pi()` expose private state; `rv6xx_generate_steps()` and related helpers build SCLK transition tables; `rv6xx_program_*` functions fill per-level clock/voltage/timing registers; `rv6xx_dpm_enable()`, `rv6xx_dpm_disable()`, `rv6xx_dpm_set_power_state()`, `rv6xx_dpm_init()` are the main lifecycle hooks; `rv6xx_parse_power_table()` converts ATOM PowerPlay data into `radeon_ps` entries.
- Dependencies: heavy use of `r600_*` helpers, ATOM BIOS clock/voltage queries, MMIO macros from `rv6xxd.h`, and generic Radeon DPM state in `rdev->pm.dpm`. Debug output depends on `seq_file`.
- Integration role: this is the RV6xx-family DPM implementation plugged into the wider Radeon PM framework. It consumes BIOS power tables, fills `ps_priv`/`dpm.priv`, updates UVD clocks around engine-clock changes, and programs hardware thresholds/indices consumed by the generic R600 power-level machinery.
- Risks: there are likely correctness bugs visible in this file alone. In `rv6xx_calculate_voltage_stepping_parameters()`, the final `else` assigns `medium_vddc_index` instead of `low_vddc_index`. In `rv6xx_dpm_init()`, the `ret` tests around `radeon_atom_get_clock_dividers()` appear inverted and may use `dividers` on failure. Several helpers ignore return values from lower-level programming calls, so invalid divider/voltage inputs may silently degrade setup.
- Study notes: unlike RV770, the transition logic here is explicit and stepwise: drop to safe voltage/gen1/backbias, generate intermediate SCLK entries, switch levels, then rebuild the steady-state stepping table.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xx_dpm.h`
- Purpose: private data model for RV6xx DPM.
- Important symbols: `struct rv6xx_sclk_stepping` models one synthesized engine-clock step; `struct rv6xx_pm_hw_state` stores per-level SCLK/MCLK/VDDC/backbias/PCIe-gen2 settings plus selected indices and activity thresholds; `struct rv6xx_power_info` is the top-level runtime state hung off `rdev->pm.dpm.priv`; `struct rv6xx_pl` and `struct rv6xx_ps` hold low/medium/high BIOS power levels.
- Dependencies: sized by `R600_PM_*` constants from `r600_dpm.h`; used as `ps_priv` behind generic `struct radeon_ps`.
- Integration role: defines the ABI between `rv6xx_dpm.c`’s parser/programmer code and the generic Radeon DPM containers.
- Risks: structure layout is tightly coupled to hard-coded three-level assumptions and fixed array counts; changes in generic PM constants would ripple here.
- Study notes: only low/medium/high power levels are represented, with UVD defaults defined as `RV6XX_DEFAULT_VCLK_FREQ` and `RV6XX_DEFAULT_DCLK_FREQ`.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv6xxd.h`
- Purpose: RV6xx power-management and related MMIO/indirect register definitions.
- Important symbols: `GENERAL_PWRMGT`, `MCLK_PWRMGT_CNTL`, `MPLL_FREQ_LEVEL_0`, `VID_RT`, `TARGET_AND_CURRENT_PROFILE_INDEX`, `VID_UPPER_GPIO_CNTL`, `CG_DISPLAY_GAP_CNTL`, `CG_THERMAL_CTRL`, `CG_SPLL_SPREAD_SPECTRUM_LOW`, `CG_MPLL_SPREAD_SPECTRUM`, `RAMCFG`, `SQM_RATIO`, `ARB_RFSH_RATE`, `LVTMA_DATA_SYNCHRONIZATION`, and the PCIe indirect register blocks.
- Dependencies: consumed by `rv6xx_dpm.c` through `RREG32*`/`WREG32*` accessors.
- Integration role: this header is the hardware-facing contract for RV6xx DPM register programming and status reads.
- Risks: bit positions differ from later families, so accidental cross-family reuse would misprogram hardware. The file also mixes normal, PCIe indirect, and PCIe-port indirect registers; callers must use the correct accessor family.
- Study notes: `TARGET_AND_CURRENT_PROFILE_INDEX` explains how current DPM level is decoded in debugfs/current-clock readers.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv730_dpm.c`
- Purpose: RV730/RV710-specific helpers for the broader RV7xx SMC-based DPM path.
- Important symbols: `rv730_populate_sclk_value()` and `rv730_populate_mclk_value()` serialize PLL settings into SMC structures; `rv730_read_clock_registers()` snapshots boot register values; `rv730_populate_smc_acpi_state()` and `rv730_populate_smc_initial_state()` build low-power/boot SMC states; `rv730_program_memory_timing_parameters()` writes MC timing slots; `rv730_start_dpm()`/`rv730_stop_dpm()` toggle runtime DPM; `rv730_program_dcodt()`/`rv730_get_odt_values()` handle memory ODT programming.
- Dependencies: uses `rv770_get_pi()` state, ATOM divider/SS helpers, `rv730d.h` register macros, and SMC structure layouts from the RV770 DPM code.
- Integration role: `rv770_dpm.c` dispatches here for `CHIP_RV730` and `CHIP_RV710` when it needs family-specific clock images or timing/ODT behavior.
- Risks: `rv730_populate_mclk_value()` appears to clear `mpll_ss2` but then writes `CLK_V(clk_v)` back into `mpll_ss`, which looks suspicious and could be a register-target typo. Several state-building routines assume the cached boot register snapshot is valid input for later synthesized states.
- Study notes: RV730 ACPI state explicitly bypasses and resets PLL paths rather than just lowering frequencies; memory timing programming stores per-state values into dedicated `_1/_2/_3` registers after temporarily asking ATOM to program timings.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv730d.h`
- Purpose: RV730-specific register definitions for SPLL/MPLL control, DPM control, display gap, memory timing, and ODT pads.
- Important symbols: `CG_SPLL_FUNC_CNTL*`, `CG_MPLL_FUNC_CNTL*`, `CG_TCI_MPLL_SPREAD_SPECTRUM*`, `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `TCI_MCLK_PWRMGT_CNTL`, `TCI_DLL_CNTL`, `CG_AT`, `CG_SPLL_SPREAD_SPECTRUM*`, `MC_ARB_DRAM_TIMING*`, `MC_ARB_RFSH_RATE`, and `MC4_IO_*_PAD_CNTL_*`.
- Dependencies: used directly by `rv730_dpm.c`.
- Integration role: supplies the family-specific register ABI for RV730/RV710 DPM state serialization and memory-timing control.
- Risks: the same conceptual controls exist in other headers with different offsets/bit definitions, so include discipline is critical.
- Study notes: the TCI-prefixed memory-control registers distinguish this family from RV770 and RV740 variants.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv740_dpm.c`
- Purpose: RV740-specific DPM helpers, mainly for SMC serialization of clocks and RV740/GDDR5 memory behaviors.
- Important symbols: `rv740_get_decoded_reference_divider()` maps encoded refdiv values; `dll_speed_table` plus `rv740_get_dll_speed()` choose DLL settings from memory rate; `rv740_populate_sclk_value()` and `rv740_populate_mclk_value()` build SMC PLL images; `rv740_read_clock_registers()` snapshots runtime values; `rv740_populate_smc_acpi_state()` builds the ACPI state; `rv740_enable_mclk_spread_spectrum()` and `rv740_get_mclk_frequency_ratio()` expose RV740-only controls used elsewhere.
- Dependencies: uses `rv770_get_pi()`, ATOM divider/SS info, RV740 register macros, and RV770 SMC structure types.
- Integration role: selected from `rv770_dpm.c` for `CHIP_RV740` when constructing or toggling SMC-managed states.
- Risks: invalid encoded reference dividers produce an error path that aborts MCLK serialization. The GDDR5/non-GDDR5 DLL-speed logic is table-driven and hard-coded, so bad thresholds would directly affect memory stability.
- Study notes: RV740 differs materially from RV730/RV770 by exposing separate AD/DQ MPLL programming and explicit DLL-speed selection.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv740d.h`
- Purpose: RV740 MMIO definitions for SPLL/MPLL/DLL/spread-spectrum control.
- Important symbols: `CG_SPLL_FUNC_CNTL*`, `MPLL_CNTL_MODE`, `MPLL_AD_FUNC_CNTL*`, `MPLL_DQ_FUNC_CNTL*`, `MCLK_PWRMGT_CNTL`, `DLL_CNTL`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_SS1`, and `MPLL_SS2`.
- Dependencies: consumed by `rv740_dpm.c` and some RV770 DPM branches.
- Integration role: hardware-definition layer for RV740-specific clock programming.
- Risks: field encodings differ from both RV730 and RV770, especially post-divider and SS layout, so mixing helpers across families would be unsafe.
- Study notes: the header shows why RV740 needs dedicated helper code: separate AD/DQ MPLL paths, encoded post-dividers, and standalone SS enable in `MPLL_CNTL_MODE`.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770.c`
- Purpose: core ASIC driver for RV770-family GPUs covering bring-up, suspend/resume, memory-controller setup, GART/AGP, CP microcode loading, UVD init/clock programming, page flipping, temperature reading, and family-specific hardware defaults.
- Important symbols: `rv770_set_uvd_clocks()` programs UVD PLLs; `rv770_init_golden_registers()` applies large hard-coded register sequences per chip; `rv770_gpu_init()` is the main graphics-engine configuration routine; `rv770_pcie_gart_enable()/disable()` and `rv770_mc_program()/rv770_mc_init()` set up VM/MC; `rv770_startup()`, `rv770_init()`, `rv770_resume()`, `rv770_suspend()`, `rv770_fini()` are lifecycle entry points; `rv770_pcie_gen2_enable()` handles initial PCIe Gen2 negotiation.
- Dependencies: firmware blobs, PCI/DRM objects, ATOM BIOS, many `r600_*`/`radeon_*` helpers, and RV770 register definitions.
- Integration role: this is the main non-DPM hardware backend for the R7xx family. DPM code calls into it for UVD clocks and clock-source queries, while probe/resume paths rely on it for the entire device startup sequence.
- Risks: much of the file is dense register programming with hard-coded magic tables. Error handling is mixed: some failures abort bring-up cleanly, others just log. `rv770_pcie_gen2_enable()` directly pokes config and sideband registers with limited validation.
- Study notes: golden-register arrays are effectively silicon tuning data. `rv770_gpu_init()` contains most family differentiation for RV770/RV730/RV710/RV740, while DPM logic lives separately in `rv770_dpm.c`.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770.h`
- Purpose: small private header exposing a minimal RV770-family API.
- Important symbols: declarations for `rv770_set_clk_bypass_mode()`, `rv770_get_ps()`, and `rv770_get_pi()`.
- Dependencies: depends only on forward declarations of `struct radeon_device` and `struct radeon_ps`.
- Integration role: lets sibling source files use typed accessors for `ps_priv` and `dpm.priv` without re-declaring internals.
- Risks: intentionally thin; most type safety depends on matching the hidden private structs in other compilation units.
- Study notes: this header signals the intended abstraction boundary for RV770 family helper reuse.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dma.c`
- Purpose: DMA-engine copy implementation for RV770-family GPUs, used for GPU page moves.
- Important symbols: `rv770_copy_dma()` builds one or more `DMA_PACKET_COPY` commands, synchronizes against a reservation object, emits a fence, and returns that fence to the caller.
- Dependencies: Radeon ring APIs, sync/fence helpers, `dma_resv`, and DMA packet macros from `rv770d.h`.
- Integration role: fits the Radeon TTM/copy callback path for BO migration and paging work on r7xx hardware.
- Risks: transfers are chunked by a `0xFFFF` dword hardware limit; callers must already provide sane GPU addresses/page counts. Address writes mask low two bits, so alignment assumptions are implicit rather than validated.
- Study notes: the ring reservation size formula (`num_loops * 5 + 8`) reflects 5 dwords per copy packet plus fence/overhead.

## `sources/bpf-next/drivers/gpu/drm/radeon/rv770_dpm.c`
- Purpose: main RV7xx DPM implementation using an SMC-resident state table and firmware messages. It parses ATOM PowerPlay data, constructs SMC states, manages voltage/MVDD/backbias/thermal/PCIe/spread-spectrum features, and switches runtime power states.
- Important symbols: `rv770_get_ps()`/`rv770_get_pi()`/`evergreen_get_pi()` expose private state; `rv770_convert_power_level_to_smc()` and `rv770_convert_power_state_to_smc()` serialize BIOS states; `rv770_init_smc_table()`, `rv770_upload_sw_state()`, `rv770_upload_firmware()` drive SMC setup; `rv770_dpm_enable()`, `rv770_dpm_disable()`, `rv770_dpm_set_power_state()`, `rv770_dpm_init()` are the lifecycle hooks; `rv7xx_parse_power_table()` ingests ATOM PowerPlay tables; family dispatches call into `rv730_dpm.c` and `rv740_dpm.c`.
- Dependencies: extensive use of ATOM BIOS clock/voltage/memory helpers, SMC SRAM/message helpers, R600 generic DPM support, register headers for multiple families, and UVD clock helpers from `rv770.c`.
- Integration role: this is the central DPM backend for RV770/RV730/RV710/RV740. It owns `rdev->pm.dpm.priv`, programs the SMC table layout, toggles thermal interrupt support, and bridges generic Radeon PM requests into family-specific SMC state changes.
- Risks: large cross-family branching surface. `rv7xx_parse_pplib_non_clock_info()` uses `ucNonClockSize` as a version gate for deciding whether `ulVCLK/ulDCLK` are valid, which is an unusual proxy for table revision. Many features default on (`gfx_clock_gating`, `mg_clock_gating`, `dynamic_pcie_gen2`, `ulps` flag, thermal protection) and rely on later checks rather than conservative enablement.
- Study notes: compared with `rv6xx_dpm.c`, the state switch path here is much higher-level: halt SMC, upload new SW state, optionally retime memory/ODT, resume SMC, and send a switch message. The helper files mostly exist to synthesize correct per-family PLL register images for that SMC table.
