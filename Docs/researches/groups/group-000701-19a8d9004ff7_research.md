## `sources/bpf-next/arch/arm/mach-omap1/i2c.c`
Purpose: OMAP1 board-level I2C bus registration shim that creates `omap_i2c` platform devices, sets SoC-specific `omap_i2c_bus_platform_data`, and honors `i2c_bus=` bootargs. Important symbols: `omap_i2c_add_bus()`, `omap_register_i2c_bus()`, `omap_register_i2c_bus_cmdline()`, `i2c_pdata[]`, `OMAP_I2C_CMDLINE_SETUP`, hardcoded `OMAP1_I2C_BASE` and `INT_I2C`. Dependencies/integration: relies on pin mux via `omap_cfg_reg(I2C_SDA/I2C_SCL)`, platform device registration, and Linux I2C board-info registration. Risks/study notes: only supports `bus_id <= 1` in `omap_i2c_add_bus()` but command-line/array sizing allows up to 4 controllers, so the public API surface is broader than the actual OMAP1 implementation here; resource/device arrays are statically shared and only sized for one device.

## `sources/bpf-next/arch/arm/mach-omap1/i2c.h`
Purpose: exposes OMAP1 I2C registration helpers while compiling away calls when `CONFIG_I2C_OMAP` is disabled. Important symbols: `omap_i2c_add_bus()`, `omap_register_i2c_bus()`, `omap_register_i2c_bus_cmdline()`. Dependencies/integration: includes only forward declarations, so consumers depend on platform-data types from other headers. Risks/study notes: disabled-config stubs return success-like `0`, which simplifies board code but can hide missing I2C support.

## `sources/bpf-next/arch/arm/mach-omap1/id.c`
Purpose: detects OMAP1 CPU/revision by reading several ID registers and matching against `omap_ids[]`. Important symbols: `omap_get_jtag_id()`, `omap_get_die_rev()`, `omap_check_revision()`, exported `omap_rev()`, `omap_revision`. Dependencies/integration: uses low-level `omap_readl()` accessors, fills global `system_serial_high/low`, and feeds SoC classification helpers used elsewhere. Risks/study notes: detection is heuristic because hardware ID registers are inconsistent across variants; matching is performed in three increasingly specific passes, and `omap_ids[]` contains duplicate-looking entries, suggesting accumulated board/errata knowledge rather than a clean taxonomy.

## `sources/bpf-next/arch/arm/mach-omap1/io.c`
Purpose: installs early static MMIO mappings for OMAP1 and provides exported raw physical-address access helpers. Important symbols: `omap1_io_desc[]`, `omap1_map_io()`, `omap1_init_early()`, `omap_read{b,w,l}()`, `omap_write{b,w,l}()`. Dependencies/integration: called during machine setup before most drivers; `omap1_init_early()` also runs revision detection and TIPB erratum workaround. Risks/study notes: exported direct-access helpers bypass normal `ioremap()` discipline and are explicitly discouraged in the comment, but they underpin much of the older mach code.

## `sources/bpf-next/arch/arm/mach-omap1/iomap.h`
Purpose: defines the base physical/virtual mapping constants for the shared OMAP1 IO window. Important symbols: `OMAP1_IO_PHYS`, `OMAP1_IO_SIZE`, `OMAP1_IO_VIRT`. Dependencies/integration: used by mapping code and address translation macros elsewhere. Risks/study notes: tiny header, but these constants are ABI-relevant for all hardcoded register accesses in this subtree.

## `sources/bpf-next/arch/arm/mach-omap1/irq.c`
Purpose: implements OMAP1 interrupt controller setup and top-level IRQ dispatch across variant-specific interrupt banks. Important symbols: `struct omap_irq_bank`, bank tables for 1510/310/1610, `omap1_handle_irq()`, `omap1_init_irq()`, `omap_irq_set_cfg()`, generic-chip allocation in `omap_alloc_gc()`. Dependencies/integration: depends on CPU detection, hardcoded controller register layouts from `hardware.h`, Linux `irq_domain`/generic IRQ chip infrastructure, and installs itself via `set_handle_irq()`. Risks/study notes: assumes bank 0/1 existence in several places (`omap_ack_irq()`, pending-clear path), so correctness depends on selected bank tables; uses legacy IRQ number allocation plus an offset computation for L2 cascade handling that is subtle and worth tracing alongside `NR_IRQS_LEGACY`.

## `sources/bpf-next/arch/arm/mach-omap1/irqs.h`
Purpose: central legacy IRQ-number map for OMAP1 families, including variant-specific aliases and GPIO/MPUIO ranges. Important symbols: hundreds of `INT_*` macros, `IH2_BASE`, `OMAP_IRQ_END`, `OMAP_IRQ_BIT()`. Dependencies/integration: consumed throughout mach and driver glue for resource tables and wakeup masking. Risks/study notes: this is a static numbering contract; many values differ by chip family, so callers must pair the right macro set with CPU detection rather than assuming one universal map.

## `sources/bpf-next/arch/arm/mach-omap1/mcbsp.c`
Purpose: registers OMAP1 McBSP instances as platform devices with SoC-specific MMIO/IRQ/DMA resources and DSP clock gating hooks. Important symbols: `omap1_mcbsp_request/free()`, `omap1_mcbsp_ops`, `omap15xx_mcbsp_res`, `omap16xx_mcbsp_res`, `omap_mcbsp_register_board_cfg()`, `omap1_mcbsp_init()`. Dependencies/integration: ties into the clock framework (`api_ck`, `dsp_ck`), DSP reset register `DSP_RSTCT2`, ASoC McBSP platform data, and platform bus. Risks/study notes: DSP clock lifecycle is reference-counted manually with `dsp_use`; failure paths mostly skip devices silently, so missing channels may degrade functionality without hard failure.

## `sources/bpf-next/arch/arm/mach-omap1/mmc.h`
Purpose: declares OMAP1 MMC geometry and the optional `omap1_init_mmc()` hook. Important symbols: controller counts, base addresses, `OMAP1_MMC_SIZE`, `omap1_init_mmc()`. Dependencies/integration: board code passes arrays of `struct omap_mmc_platform_data *`. Risks/study notes: header only; controller count differs by 15xx vs 16xx, so callers need correct `nr_controllers`.

## `sources/bpf-next/arch/arm/mach-omap1/mtd-xip.h`
Purpose: OMAP1-specific execute-in-place timing/idle primitives for `linux/mtd/xip.h`. Important symbols: `xip_omap_mpu_timer_regs_t`, `xip_omap_mpu_timer_read()`, `xip_irqpending()`, `xip_currtime()`, `xip_elapsed_since()`, `xip_cpu_idle()`. Dependencies/integration: depends on OMAP1 IO mapping and timer register layout, and intentionally avoids higher-level kernel services. Risks/study notes: timing math is approximate by design; macros touch interrupt controller and timer hardware directly, so any register-layout mismatch would affect XIP wait behavior.

## `sources/bpf-next/arch/arm/mach-omap1/mux.c`
Purpose: OMAP1 pinmux database plus runtime register programming for mux/pull configuration. Important symbols: huge `omap1xxx_pins[]`, `omap1_cfg_reg()`, global `mux_cfg`, `omap_mux_register()`, exported `omap_cfg_reg()`, `omap1_mux_init()`. Dependencies/integration: uses `struct pin_config` from `mux.h`, low-level MMIO helpers, CPU checks, and optional debug/warning configs. Risks/study notes: the function warns when current register state differs from requested state, treating pinmux programming as something that should usually be one-time and predictable; table coverage is large but still variant-limited to 15xx/16xx in this file.

## `sources/bpf-next/arch/arm/mach-omap1/mux.h`
Purpose: defines the OMAP1 pin-config data model and table-building macros used by `mux.c`. Important symbols: `MUX_CFG`, `MUX_CFG_7XX`, `struct pin_config`, `struct omap_mux_cfg`, `omap1_mux_init()`, `omap_mux_register()`. Dependencies/integration: pulls raw register names from `linux/soc/ti/omap1-mux.h`. Risks/study notes: macro-generated initializers encode register names and bit semantics into static tables; mistakes here propagate silently into many subsystems.

## `sources/bpf-next/arch/arm/mach-omap1/ocpi.c`
Purpose: minimal OMAP16xx OCPI bridge enablement, mainly for USB OHCI access. Important symbols: `ocpi_enable()`, module init/exit, `ocpi_ck`, `OCPI_PROT`, `OCPI_SEC`. Dependencies/integration: depends on CPU check, clock `l3_ocpi_ck`, and exported `ocpi_enable()` referenced by USB setup. Risks/study notes: enable path clears low protection/security bits broadly rather than configuring fine-grained windows; no real disable/reset path is implemented.

## `sources/bpf-next/arch/arm/mach-omap1/omap-dma.c`
Purpose: large legacy OMAP system DMA driver plus exported platform DMA API for OMAP1/OMAP2-style clients. Important symbols: global platform callbacks `p`/`d`, channel state `dma_chan[]`, request/start/stop/free APIs, IRQ handler `omap1_dma_irq_handler()`, platform-driver probe/remove, cmdline `omap_dma_reserve_ch=`. Dependencies/integration: depends heavily on `struct omap_system_dma_plat_info`, SoC-specific register ops, legacy drivers using direct DMA API, and variant errata flags. Risks/study notes: this file mixes generic platform-driver setup with many OMAP1-specific behaviors and compile-guarded client APIs; linked-channel logic, 1510 compatibility mode, and errata workarounds make control flow subtle. Memory barriers around start/stop are important for DMA visibility semantics.

## `sources/bpf-next/arch/arm/mach-omap1/opp.h`
Purpose: declares the OMAP1 MPU rate-table entry format. Important symbols: `struct mpu_rate`, external `omap1_rate_table[]`. Dependencies/integration: used by clock/OPP code, with fields mapping directly to CKCTL and DPLL programming. Risks/study notes: compact but hardware-facing; `flags` encode chip-family applicability.

## `sources/bpf-next/arch/arm/mach-omap1/opp_data.c`
Purpose: provides the static OMAP1 MPU/DPLL operating-point table. Important symbols: `omap1_rate_table[]`, entries with `rate`, `xtal`, `pll_rate`, `ckctl_val`, `dpllctl_val`, and family flags like `CK_16XX`. Dependencies/integration: consumed by clock-rate selection code, including SRAM-assisted clock reprogramming. Risks/study notes: table is effectively hardware policy data; comments note CKCTL bit ordering differs from comment ordering, which is easy to misread.

## `sources/bpf-next/arch/arm/mach-omap1/pm.c`
Purpose: implements OMAP1 idle and suspend-to-RAM behavior, including register save/restore, SRAM suspend trampoline use, wakeup IRQ masking, and debugfs/sysfs interfaces. Important symbols: `omap1_pm_idle()`, `omap1_pm_suspend()`, `omap_pm_wakeup_setup()`, `enable_dyn_sleep`, `omap_sram_suspend`, `omap_pm_ops`, `sleep_while_idle` sysfs attribute. Dependencies/integration: depends on DMA activity checks, timer support, serial wake hooks, SRAM-copied assembly from `sleep.S`, many register-save macros from `pm.h`, and Linux suspend core. Risks/study notes: correctness depends on variant-specific save lists and timer availability; idle sleep is deliberately disabled unless both 32K timer and DM timer support exist. Wakeup masking is board/SoC-specific and conservative.

## `sources/bpf-next/arch/arm/mach-omap1/pm.h`
Purpose: shared PM constants, save/restore macros, assembler-visible offsets, and suspend symbol declarations. Important symbols: `CLKGEN_REG_ASM_BASE`, sleep request constants, `ARM_SAVE/DSP_SAVE/ULPD_SAVE/...`, save-state enums, `omap1510_cpu_suspend()`, `omap1610_cpu_suspend()`. Dependencies/integration: consumed by both C PM code and `sleep.S`, so it defines cross-language ABI. Risks/study notes: enum ordering sizes the save arrays in `pm.c`; any mismatch between macros, arrays, and assembly assumptions is critical.

## `sources/bpf-next/arch/arm/mach-omap1/pm_bus.c`
Purpose: wires platform devices on OMAP1 into a default runtime-PM domain using `pm_clk`. Important symbols: `default_pm_domain`, `platform_bus_notifier`, `omap1_pm_runtime_init()`. Dependencies/integration: attaches to `platform_bus_type`, expects device clocks named `"ick"`/`"fck"`. Risks/study notes: minimal glue, but the clock-name convention is part of the integration contract.

## `sources/bpf-next/arch/arm/mach-omap1/reset.c`
Purpose: provides OMAP1 restart and reset-source decoding. Important symbols: `omap1_restart()`, `omap1_get_reset_sources()`, `ARM_SYSST_*` bit positions, standardized reset-source IDs. Dependencies/integration: restart path includes a 5912-specific DPLL workaround; reset-source format is intended for common watchdog/reset consumers. Risks/study notes: source decoding reads raw latched hardware status and maps it into a normalized bitset, so consumers should not assume exact register semantics.

## `sources/bpf-next/arch/arm/mach-omap1/serial.c`
Purpose: registers OMAP1 UARTs as a `serial8250` platform device, initializes clocks/MMIO, and optionally configures serial wakeup via GPIO remuxing. Important symbols: `serial_platform_data[]`, `omap_serial_reset()`, `omap_serial_init()`, `omap_serial_wake_trigger()`, `omap_serial_wakeup_init()`. Dependencies/integration: uses clock framework, pinmux, 8250 platform glue, and optional `CONFIG_OMAP_SERIAL_WAKE` GPIO descriptors. Risks/study notes: UART clock rates differ by SoC and are set manually; mappings are permanent `ioremap()`s. Wakeup support depends on re-routing RX pins to GPIOs during sleep, which is fragile but clearly intentional.

## `sources/bpf-next/arch/arm/mach-omap1/serial.h`
Purpose: declares debug/UART constants and the early serial init hook. Important symbols: `OMAP_UART_INFO_OFS`, `OMAP1510_BASE_BAUD`, `OMAP16XX_BASE_BAUD`, `OMAP1UART{1,2,3}`, `omap_serial_init()`. Dependencies/integration: used by decompressor/debug-LL and machine serial setup. Risks/study notes: comments document boot-time ABI assumptions around a scratch RAM location for UART config.

## `sources/bpf-next/arch/arm/mach-omap1/sleep.S`
Purpose: SRAM-resident low-level suspend/resume assembly for OMAP1510 and OMAP16xx. Important symbols: `omap1510_cpu_suspend`, `omap1610_cpu_suspend`, exported size symbols, direct use of PM constants from `pm.h`. Dependencies/integration: copied into SRAM by PM code, receives saved `ARM_IDLECT1/2` values from C, manipulates EMIFS/EMIFF and CPU idle instructions directly. Risks/study notes: assembly embeds variant-specific errata handling and hardcoded nop delays; `pm.h` offsets and register meanings are effectively an ABI for this code.

## `sources/bpf-next/arch/arm/mach-omap1/soc.h`
Purpose: thin local aggregation header for legacy OMAP1 SoC definitions. Important symbols: includes `hardware.h`, `irqs.h`, and `<asm/irq.h>`. Dependencies/integration: used to hide eventual migration from old global headers. Risks/study notes: no logic, but many files depend on it for the local namespace.

## `sources/bpf-next/arch/arm/mach-omap1/sram-init.c`
Purpose: detects/maps on-chip SRAM, manages a simple top-down executable SRAM allocator, and copies selected routines there with `fncpy`. Important symbols: `omap_sram_push_address()`, `omap_sram_push()`, `omap_detect_and_map_sram()`, `_omap_sram_reprogram_clock`, `omap1_sram_init()`. Dependencies/integration: uses CPU detection for SRAM size, executable mappings via `__arm_ioremap_exec`, page permission flips, and the assembly routine from `sram.S`. Risks/study notes: SRAM size is heuristic and secure SRAM must not be probed; allocator assumes a preserved bootloader prefix and no freeing.

## `sources/bpf-next/arch/arm/mach-omap1/sram.S`
Purpose: SRAM-executed helper for safely reprogramming DPLL/CKCTL clocks. Important symbols: `omap1_sram_reprogram_clock`, `omap1_sram_reprogram_clock_sz`. Dependencies/integration: copied into SRAM by `sram-init.c` and called through `omap_sram_reprogram_clock()`. Risks/study notes: directly sequences bypass/lock transitions and busy-waits for DPLL lock; parameter ordering must match the C wrapper declarations.

## `sources/bpf-next/arch/arm/mach-omap1/sram.h`
Purpose: declares SRAM helpers and the internal SRAM-resident clock-reprogram symbols. Important symbols: `omap_sram_reprogram_clock()`, `omap1_sram_init()`, `omap_sram_push()`, raw assembly symbol declarations. Dependencies/integration: shared between clock/PM code and SRAM init. Risks/study notes: comment warns that the raw assembly entry points are not for normal use; wrapper preserves the intended argument order.

## `sources/bpf-next/arch/arm/mach-omap1/tc.h`
Purpose: register map and helper macros for the OMAP Traffic Controller and EMIFS/EMIFF windows. Important symbols: `TCMIF_BASE`, `OMAP_TC_*_PRIOR`, `EMIFS_CONFIG`, `EMIFF_SDRAM_CONFIG`, chip-select physical regions, `EMIFS_CCS(n)`, `EMIFS_ACS(n)`. Dependencies/integration: used by DMA priority code, PM suspend assembly/C, and memory-controller setup. Risks/study notes: values are hardcoded and hardware-facing; chipselect region macros shape external memory mappings.

## `sources/bpf-next/arch/arm/mach-omap1/time.c`
Purpose: initializes OMAP1 timer infrastructure, preferring the 32K timer and falling back to MPU timers. Important symbols: MPU timer helpers, `clockevent_mpu_timer1`, clocksource/sched_clock setup from timer2, `omap1_timer_init()`. Dependencies/integration: depends on clock init, mux init, IRQ definitions, and optional `CONFIG_OMAP_MPU_TIMER`. Risks/study notes: fallback behavior is explicit: `omap_32k_timer_init()` failure triggers MPU timer setup. MPU timer code uses down-counting semantics and bitwise complement for timekeeping.

## `sources/bpf-next/arch/arm/mach-omap1/timer.c`
Purpose: registers OMAP1610 dual-mode timers as platform devices with resources and platform data. Important symbols: GPTIMER base constants, `omap1_dm_timer_set_src()`, `omap1_dm_timer_init()`, `OMAP1_DM_TIMER_COUNT`. Dependencies/integration: requires OMAP16xx, uses `MOD_CONF_CTRL_1` source selection, and feeds the generic `omap_timer` driver via `dmtimer_platform_data`. Risks/study notes: resource tables are generated per timer in a loop; failures abort init mid-stream, so partial registration is possible.

## `sources/bpf-next/arch/arm/mach-omap1/timer32k.c`
Purpose: provides OMAP1 32KHz timer clockevent plus 32K sync counter clocksource/sched_clock/persistent-clock support. Important symbols: `clockevent_32k_timer`, `omap_init_clocksource_32k()`, `omap_read_persistent_clock64()`, `sync32k_cnt_reg`, `omap_32k_timer_init()`. Dependencies/integration: only enables on OMAP16xx, uses a separate sync counter IP block and clock `omap_32ksync_ick`, and registers with generic timekeeping frameworks. Risks/study notes: revision-scheme bits choose between two counter register offsets, so this file encodes IP-version compatibility logic that is easy to miss.

## `sources/bpf-next/arch/arm/mach-omap1/usb.c`
Purpose: board/platform USB glue for OMAP1 OTG, UDC, OHCI, and transceiver/pinmux setup. Important symbols: `omap1_usb_init()`, per-port `omap1_usb{0,1,2}_init()`, `omap_otg_init()`, static `udc_device`, `ohci_device`, optional `otg_device`, plus 1510 local-bus/MMU setup helpers. Dependencies/integration: depends on pinmux, OCPI enablement, clock/power registers, platform USB config callbacks, and build-time USB config options. Risks/study notes: behavior is heavily mode- and SoC-dependent, with many hardcoded electrical/pin assumptions. OMAP1510 OHCI requires special DMA address translation through the local bus MMU, which is one of the most hardware-specific integration points in this subset.

## `sources/bpf-next/arch/arm/mach-omap1/usb.h`
Purpose: small USB glue header exposing `omap1_usb_init()` and OHCI base constants. Important symbols: `is_usb0_device(config)`, `OMAP1_OHCI_BASE`, `OMAP_OHCI_BASE`. Dependencies/integration: wraps platform-data headers and conditionally compiles to a no-op when USB support is absent. Risks/study notes: `is_usb0_device()` is config-based, not runtime-mode-based, which the header comment already calls out as a simplification.

## `sources/bpf-next/arch/arm/mach-omap2/Kconfig`
Purpose: Kconfig entrypoint for OMAP2+/AM/DM/DRA family support, feature selection, and board/soc options. Important symbols: `ARCH_OMAP2/3/4`, `SOC_AM33XX`, `SOC_DRA7XX`, `ARCH_OMAP2PLUS`, `ARCH_OMAP2PLUS_TYPICAL`, PM/clock/interconnect selects. Dependencies/integration: drives which mach-omap2 source files build and which subsystems are selected automatically. Risks/study notes: this file encodes substantial architectural policy through `select`; `ARCH_OMAP2PLUS` is the shared umbrella enabling IRQ, PM domains, pinctrl, timer, and GPMC infrastructure.

## `sources/bpf-next/arch/arm/mach-omap2/Makefile`
Purpose: build manifest for mach-omap2 object composition under different SoC/config combinations. Important symbols: `obj-y`, grouped variables like `hwmod-common`, `secure-common`, per-SoC conditionals, generated `pm-asm-offsets.h` rule. Dependencies/integration: translates Kconfig choices into compiled platform support; also governs SRAM/PM/clockdomain/powerdomain inclusion. Risks/study notes: valuable for understanding integration boundaries quickly, especially which code is OMAP2-common vs SoC-specific vs PM-only.

## `sources/bpf-next/arch/arm/mach-omap2/am33xx-restart.c`
Purpose: restart implementation for AM33xx with an EMU pin erratum workaround. Important symbols: `am33xx_advisory_1_0_36()`, `am33xx_restart()`, `prm_reboot_mode`. Dependencies/integration: touches control-module pinmux registers, stores reboot mode for PRM code, and finally calls `omap_prm_reset_system()`. Risks/study notes: workaround only changes mux mode, not GPIO output state directly; delay is based on electrical assumptions documented in comments.

## `sources/bpf-next/arch/arm/mach-omap2/am33xx.h`
Purpose: basic AM33xx/AM43xx address constants. Important symbols: `L4_SLOW_AM33XX_BASE`, `AM33XX_SCM_BASE`, `AM33XX_CTRL_BASE`, `AM33XX_PRCM_BASE`, `AM43XX_PRCM_BASE`, `AM33XX_TAP_BASE`. Dependencies/integration: shared by low-level AM33xx code needing base addresses. Risks/study notes: tiny hardware map header; correctness is foundational for all later register definitions.

## `sources/bpf-next/arch/arm/mach-omap2/board-generic.c`
Purpose: DT machine-description file for many OMAP2+ boards/SoCs, plus generic init helpers. Important symbols: `omap_generic_init()`, `omap_init_time_of()`, many `DT_MACHINE_START(...)` blocks, `omap_dt_match_table`, special N900 `rx51_reserve()`. Dependencies/integration: links machine compatibles to map_io/init/restart functions and late quirks. Risks/study notes: this is the main boot-time dispatch table for DT platforms; the N900 path preserves ATAG data for legacy userspace, which is an atypical but important compatibility detail.

## `sources/bpf-next/arch/arm/mach-omap2/board-n8x0.c`
Purpose: board-specific legacy pdata glue for Nokia N800/N810/N810 WiMAX, covering USB, SPI, MMC, Menelaus PMIC, and late GPIO lookup tables. Important symbols: `board_caps`, `n8x0_usb_init()`, `n8x0_mmc_*` helpers, `mmc1_data`, `n8x0_menelaus_platform_data`, `n8x0_legacy_init()`. Dependencies/integration: depends on DT-compatible matching to classify board, then registers SPI board info, USB TUSB6010 config, MMC power/cover callbacks, and Menelaus services. Risks/study notes: lots of board policy is embedded here, especially slot multiplexing/power control via Menelaus; MMC behavior differs materially between N800 and N810.

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpll.c`
Purpose: OMAP2-specific DPLL idle-policy hooks for the TI clock framework. Important symbols: `_allow_idle()`, `_deny_idle()`, `clkhwops_omap2xxx_dpll`. Dependencies/integration: operates through `clk_hw_omap`/`dpll_data` and CM helper functions. Risks/study notes: deliberately minimal; only autoidle policy is handled here, not rate programming.

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpllcore.c`
Purpose: implements composite DPLL/core-clock rate recalculation and reprogramming for OMAP2xxx. Important symbols: `dpll_core_ck`, `omap2xxx_clk_get_core_rate()`, `omap2_dpllcore_round_rate()`, `omap2_reprogram_dpllcore()`, `omap2xxx_clkt_dpllcore_init()`. Dependencies/integration: relies on PRCM set data, CM register helpers, SDRC reprogramming, and DPLL metadata in `clk_hw_omap`. Risks/study notes: switching between DPLL and DPLLx2 sources is tightly coupled to SDRAM controller retiming; the code mixes policy and hardware sequencing, so it is central to DVFS correctness.

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_virt_prcm_set.c`
Purpose: implements a virtual `virt_prcm_set` clock representing OMAP2xxx DVFS rate-set selection. Important symbols: globals `curr_prcm_set`, `rate_table`, `sys_ck_rate`, rate ops `omap2_determine_rate_to_table()` and `omap2_select_table_rate()`, DT init `omap2xxx_clkt_vps_init()`. Dependencies/integration: sits on top of PRCM tables rather than dynamically solving the whole clock tree; integrates with cpufreq via a registered clock alias `"cpufreq_ck"`. Risks/study notes: selection is based on MPU speed and xtal match, not a multidimensional optimization; this is legacy rate-set DVFS rather than modern OPP-first design.

## `sources/bpf-next/arch/arm/mach-omap2/clock.c`
Purpose: shared OMAP2+ clock-framework support and low-level feature initialization. Important symbols: `omap_clk_ll_ops`, `omap2_clk_setup_ll_ops()`, `ti_clk_init_features()`, DPLL Fint ranges and bypass capability flags. Dependencies/integration: bridges mach-specific CM/clockdomain helpers into the TI common clock code and sets SoC feature flags based on runtime CPU detection. Risks/study notes: this file is the capability shim between old mach knowledge and generic TI clock code; feature flags such as DPLL bypass modes and errata gates materially change later clock behavior.

## `sources/bpf-next/arch/arm/mach-omap2/clock.h`
Purpose: common mach-omap2 clock definitions for rate applicability flags, DPLL mode encodings, and exported setup helpers. Important symbols: `RATE_IN_*` masks, `CORE_CLK_SRC_*`, `OMAP2XXX/3XXX/4XXX_EN_DPLL_*`, `omap_clk_ll_ops`, `omap2_clk_setup_ll_ops()`, `ti_clk_init_features()`. Dependencies/integration: consumed by multiple OMAP2 clock source files and shared TI clock-provider code. Risks/study notes: these constants are the semantic glue for interpreting PRCM register values across SoC generations.

## `sources/bpf-next/arch/arm/mach-omap2/clock2xxx.h`
Purpose: tiny OMAP2xxx-specific clock header exposing core-rate query API. Important symbols: `omap2xxx_clk_get_core_rate()`. Dependencies/integration: included by OMAP2 DVFS/clock code needing the current core clock without duplicating calculation logic. Risks/study notes: small but central API boundary around a composite clock concept that the comments elsewhere note is somewhat awkward.
