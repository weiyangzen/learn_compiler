## `sources/bpf-next/arch/arm/mach-at91/pm.c`
- Purpose and role: core AT91 suspend/standby/backup implementation. It owns global `soc_pm`, selects standby/suspend modes, maps DT-described PM/RAM controllers, configures wake sources/quirks, copies the SRAM suspend stub, and registers `platform_suspend_ops`.
- Key symbols/config: `struct at91_soc_pm`, `struct at91_pm_bu`, `at91_pm_begin/enter/end`, `at91_pm_modes_validate/init/select`, per-SoC init entrypoints (`sam9x60_pm_init`, `sama5d2_pm_init`, `sama7_pm_init`, etc.), DT match tables for PMC/RAMC/SHDWC/wakeup sources, and Ethernet WoL quirk handling via `at91_pm_config_quirks()`. Backup mode additionally stores resume metadata and DDR PHY calibration/scratch words in securam.
- Dependencies, risks, study notes: tightly coupled to DT compatibles, PMC/SHDWC/SFRBU register layouts, assembly stub offsets in `pm_suspend.S`, and secure monitor helpers in `sam_secure.*`. Risk areas are resource lifetime/reference handling around `of_find_device_by_node()`, mode fallback logic when required controllers are absent, very SoC-specific DDR/PHY backup restore assumptions, and wake-source correctness for ULP1/WoL edge cases.

## `sources/bpf-next/arch/arm/mach-at91/pm.h`
- Purpose and role: shared PM ABI between C and assembly for AT91 suspend logic.
- Key symbols/config: PM mode constants (`AT91_PM_STANDBY`..`AT91_PM_BACKUP`), memory-controller IDs, and `struct at91_pm_data` containing PMC/RAMC/PHY/SHDWC/SFRBU pointers plus PMC metadata and selected mode.
- Dependencies, risks, study notes: included by both `pm.c` and `pm_suspend.S`; field order matters because `pm_data-offsets.c` exports offsets consumed by assembly. Any struct layout change must be reflected through regenerated offsets and reviewed against SRAM stub expectations.

## `sources/bpf-next/arch/arm/mach-at91/pm_data-offsets.c`
- Purpose and role: kbuild helper emitting numeric offsets for `struct at91_pm_data`.
- Key symbols/config: `DEFINE(PM_DATA_...)` entries for PMC, RAMC, RAMC PHY, mode, SHDWC, SFRBU, PMC MCKR offset/version/MCK count.
- Dependencies, risks, study notes: forms the C-to-assembly contract for `pm_suspend.S`. Missing or stale offsets would silently corrupt suspend behavior, so this file is effectively ABI tooling.

## `sources/bpf-next/arch/arm/mach-at91/pm_suspend.S`
- Purpose and role: suspend/resume routine executed from SRAM while DRAM and clocks are being reconfigured; handles standby, ULP0/ULP1, and backup transitions.
- Key symbols/config: `at91_pm_suspend_in_sram`, macros for self-refresh enable/disable, PLLA disable/restore, master clock switching, SAMA7-specific DDR PHY/UDDRC handling, and backup shutdown via SHDWC/SFRBU. It consumes `PM_DATA_*` offsets and stores runtime state in literal slots at the file end.
- Dependencies, risks, study notes: architecture- and SoC-conditional behavior is dense (`CONFIG_SOC_SAMA7`, `CONFIG_HAVE_AT91_SAM9X60_PLL`, CPU v7). This is the most timing/ordering-sensitive code in the set; study clock-source transitions, saved register slots, and the exact C-side initialization path that preloads the literal pool fields.

## `sources/bpf-next/arch/arm/mach-at91/sam9x60.c`
- Purpose and role: DT machine descriptor for SAM9X60.
- Key symbols/config: `sam9x60_dt_board_compat`, `DT_MACHINE_START(...).init_late = sam9x60_pm_init`.
- Dependencies, risks, study notes: only wires platform match to late PM initialization; real behavior lives in `pm.c`.

## `sources/bpf-next/arch/arm/mach-at91/sam9x7.c`
- Purpose and role: DT machine descriptor for SAM9X7.
- Key symbols/config: `sam9x7_dt_board_compat`, `.init_late = sam9x7_pm_init`.
- Dependencies, risks, study notes: thin glue; PM feature set is constrained by what `sam9x7_pm_init()` enables in `pm.c`.

## `sources/bpf-next/arch/arm/mach-at91/sam_secure.c`
- Purpose and role: minimal secure-world/OP-TEE detection and SMC wrapper for AT91 secure PM flows.
- Key symbols/config: `sam_smccc_call()`, `sam_linux_is_optee_available()`, `sam_secure_init()`, and `SAM_SIP_SMC_STD_CALL_VAL()`.
- Dependencies, risks, study notes: depends only on DT presence of `/firmware/optee`, not on the OP-TEE Linux driver. That keeps it lightweight but means availability is inferred from firmware node exposure; failed detection disables secure PM paths.

## `sources/bpf-next/arch/arm/mach-at91/sam_secure.h`
- Purpose and role: declarations/constants for secure monitor interaction.
- Key symbols/config: SMC IDs `SAMA5_SMC_SIP_SET_SUSPEND_MODE` and `...GET_SUSPEND_MODE`, plus exported helpers.
- Dependencies, risks, study notes: consumed by `pm.c` and `sama5.c`; the SMC ID values are firmware ABI.

## `sources/bpf-next/arch/arm/mach-at91/sama5.c`
- Purpose and role: machine descriptors for SAMA5-class SoCs plus secure-cache setup for SAMA5D2.
- Key symbols/config: `sama5_secure_cache_init()` calls `sam_secure_init()` and replaces `outer_cache.write_sec` with a no-op when OP-TEE is present; DT machines route to `sama5_pm_init` or `sama5d2_pm_init`.
- Dependencies, risks, study notes: intentionally avoids reprogramming L2C310 secure registers under OP-TEE. Important integration point between firmware ownership and Linux outer-cache hooks.

## `sources/bpf-next/arch/arm/mach-at91/sama7.c`
- Purpose and role: DT machine descriptor for SAMA7.
- Key symbols/config: `sama7_dt_board_compat`, `.init_late = sama7_pm_init`.
- Dependencies, risks, study notes: suspend/backup implementation is entirely delegated to `pm.c`/`pm_suspend.S`.

## `sources/bpf-next/arch/arm/mach-at91/samv7.c`
- Purpose and role: DT machine descriptor for SAMV7.
- Key symbols/config: `samv7_dt_board_compat`; no late PM hook.
- Dependencies, risks, study notes: this platform is just matched and bootstrapped; none of the AT91 PM machinery here is wired in.

## `sources/bpf-next/arch/arm/mach-axxia/Kconfig`
- Purpose and role: architecture enablement for LSI Axxia AXM55xx.
- Key symbols/config: `ARCH_AXXIA` depends on `ARCH_MULTI_V7 && ARM_LPAE`, selects AMBA/GIC/SP804/arch timer/syscon/ZONE_DMA.
- Dependencies, risks, study notes: notable constraint is mandatory DT boot and LPAE. SMP enablement is handled elsewhere via generic `CONFIG_SMP`.

## `sources/bpf-next/arch/arm/mach-axxia/Makefile`
- Purpose and role: build composition for Axxia ARM support.
- Key symbols/config: always builds `axxia.o`; conditionally builds `platsmp.o` under `CONFIG_SMP`.
- Dependencies, risks, study notes: simple wiring; `platsmp.o` contains the real secondary-CPU bringup path.

## `sources/bpf-next/arch/arm/mach-axxia/axxia.c`
- Purpose and role: machine descriptor for AXM5516-based Axxia systems.
- Key symbols/config: `axxia_dt_match` compatibles and `DT_MACHINE_START(AXXIA_DT, ...)`.
- Dependencies, risks, study notes: no custom init hooks; boot relies on DT-driven subsystems and optional SMP ops declared elsewhere.

## `sources/bpf-next/arch/arm/mach-axxia/platsmp.c`
- Purpose and role: SMP bringup for Axxia using syscon reset release and DT `cpu-release-addr`.
- Key symbols/config: `write_release_addr()`, `axxia_boot_secondary()`, `axxia_smp_prepare_cpus()`, and `CPU_METHOD_OF_DECLARE(... "lsi,syscon-release" ...)`.
- Dependencies, risks, study notes: depends on `secondary_startup`, `phys_to_virt()` access to release slots, and syscon registers `SC_CRIT_WRITE_KEY`/`SC_RST_CPU_HOLD`. There is no explicit `iounmap()` of the mapped syscon region in `axxia_boot_secondary()`, which is worth checking against expected one-shot boot usage.

## `sources/bpf-next/arch/arm/mach-bcm/Kconfig`
- Purpose and role: large architecture menu covering Broadcom mobile, iProc, BCM283x/Raspberry Pi, STB, and BCA ARM SoCs.
- Key symbols/config: top-level `ARCH_BCM`, subfamilies such as `ARCH_BCM_CYGNUS`, `ARCH_BCM_NSP`, `ARCH_BCM2835`, `ARCH_BRCMSTB`, `ARCH_BCMBCA`, plus mobile/SMP/L2-cache/SMC feature toggles.
- Dependencies, risks, study notes: Kconfig drives which bringup files and SMP/L2/secure-monitor helpers are compiled. Study `select` chains carefully because platform behavior is fragmented by family.

## `sources/bpf-next/arch/arm/mach-bcm/Makefile`
- Purpose and role: maps Broadcom Kconfig selections to board/SMP/L2/SMC objects.
- Key symbols/config: conditional objects for each family; notable special cases for `platsmp.o`, `platsmp-brcmstb.o`, `kona_l2_cache.o`, and `bcm_kona_smc.o`.
- Dependencies, risks, study notes: mixed `ifeq` and `obj-$(CONFIG_...)` logic means some SMP objects only build for built-in `y`, not modules. This matters for architecture code but is intentional in arch/arm.

## `sources/bpf-next/arch/arm/mach-bcm/bcm2711.c`
- Purpose and role: BCM2711 machine descriptor.
- Key symbols/config: `bcm2711_compat`, optional `.dma_zone_size = SZ_1G`, `.smp = smp_ops(bcm2836_smp_ops)`.
- Dependencies, risks, study notes: reuses the BCM2836 mailbox SMP path from `platsmp.c`; DMA zone sizing is the only platform-specific hook here.

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_pmb.c`
- Purpose and role: powers on secondary BCM63138 CPUs by programming Broadcom PMB/BPCM registers.
- Key symbols/config: register bit definitions for `ARM_CONTROL` / `ARM_PWR_CONTROL(x)`, `bpcm_wr_rd_mask()`, `bcm63xx_pmb_get_resources()`, and `bcm63xx_pmb_power_on_cpu()`.
- Dependencies, risks, study notes: depends on reset phandles, PMB accessors `bpcm_rd/wr`, and CPU DT nodes. The power sequencing is stateful and lock-protected; any mismatch between DT reset cells and hardware expectations breaks SMP boot.

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.c`
- Purpose and role: BCM63138 SMP glue around SCU enabling, BootLUT reset-vector setup, and PMB-powered secondary bringup.
- Key symbols/config: `scu_a9_enable()`, `bcm63138_smp_boot_secondary()`, `bcm63138_smp_prepare_cpus()`, and `CPU_METHOD_OF_DECLARE(... "brcm,bcm63138" ...)`.
- Dependencies, risks, study notes: explicitly disables VFP in SMP because CPU1 lacks a usable unit; with `CONFIG_KERNEL_MODE_NEON`, it forces UP. That policy decision is the central behavioral quirk to remember.

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_smp.h`
- Purpose and role: tiny header exposing `bcm63xx_pmb_power_on_cpu()`.
- Key symbols/config: forward declaration of `struct device_node` and the PMB helper.
- Dependencies, risks, study notes: only coordination glue between SMP and PMB code.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_5301x.c`
- Purpose and role: machine descriptor plus custom abort handler for BCM470X/BCM5301X.
- Key symbols/config: `bcm5301x_abort_handler()` ignores a specific imprecise external abort FSR, and `bcm5301x_init_early()` installs it with `hook_fault_code()`.
- Dependencies, risks, study notes: intentionally masks some PCIe-forwarded aborts, but the comment admits it can also hide genuine APB register bugs with the same FSR signature.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_cygnus.c`
- Purpose and role: Cygnus machine descriptor.
- Key symbols/config: `bcm_cygnus_dt_compat`, L2 aux defaults, `DT_MACHINE_START`.
- Dependencies, risks, study notes: pure DT-match glue.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_hr2.c`
- Purpose and role: Hurricane 2 machine descriptor.
- Key symbols/config: `bcm_hr2_dt_compat`, L2 aux defaults.
- Dependencies, risks, study notes: no extra init; this file is only selection glue.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.c`
- Purpose and role: secure monitor call transport for Broadcom Kona mobile SoCs.
- Key symbols/config: `bcm_kona_smc_init()` maps the DT-declared bounce buffer, `bcm_kona_do_smc()` issues `smc #0`, `__bcm_kona_smc()` marshals args in CPU0 context, and public `bcm_kona_smc()` forwards via `smp_call_function_single(0, ...)`.
- Dependencies, risks, study notes: secure monitor can only run on CPU0, so SMP forwarding is mandatory. Buffer mapping and cache flushing are central; failures here affect L2 enablement and any future secure services using the same path.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.h`
- Purpose and role: public API/constants for Kona secure monitor services.
- Key symbols/config: `SSAPI_ENABLE_L2_CACHE`, `SEC_ROM_RET_OK`, `SEC_EXIT_NORMAL`, init and call prototypes.
- Dependencies, risks, study notes: service ID values are firmware ABI; currently used by `kona_l2_cache.c`.

## `sources/bpf-next/arch/arm/mach-bcm/bcm_nsp.c`
- Purpose and role: Northstar Plus machine descriptor.
- Key symbols/config: `bcm_nsp_dt_compat`, L2 aux defaults.
- Dependencies, risks, study notes: SMP wakeup specifics live in generic Broadcom `platsmp.c`.

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm21664.c`
- Purpose and role: BCM21664 machine descriptor with Kona L2-cache bringup.
- Key symbols/config: `bcm21664_init()` calls `kona_l2_cache_init()`, DT compat `"brcm,bcm21664"`.
- Dependencies, risks, study notes: assumes secure monitor-backed L2 enabling path is available or harmlessly skipped.

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm23550.c`
- Purpose and role: BCM23550 machine descriptor.
- Key symbols/config: `bcm23550_dt_compat`; no platform init hook.
- Dependencies, risks, study notes: secondary boot specifics are entirely in `platsmp.c`.

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm281xx.c`
- Purpose and role: BCM281xx board file with watchdog-based restart and Kona L2 init.
- Key symbols/config: `bcm281xx_restart()` maps `"brcm,kona-wdt"` and writes a short watchdog timeout, `bcm281xx_init()` calls `kona_l2_cache_init()`.
- Dependencies, risks, study notes: restart implementation spins forever after arming reset. It depends on DT mapping of the watchdog block and assumes the watchdog reset path is functional.

## `sources/bpf-next/arch/arm/mach-bcm/board_bcm2835.c`
- Purpose and role: machine descriptor for BCM2835/2836/2837 platforms.
- Key symbols/config: compat list varies by `CONFIG_ARCH_MULTI_V6` / `V7`; `.smp = smp_ops(bcm2836_smp_ops)`.
- Dependencies, risks, study notes: BCM2836-style SMP mailbox code is reused even across the broader family list.

## `sources/bpf-next/arch/arm/mach-bcm/board_bcmbca.c`
- Purpose and role: BCMBCA DT machine plus early debug-UART IO mapping.
- Key symbols/config: `bcmbca_io_desc`, `bcmbca_map_io()`, compat currently only `"brcm,bcm6846"`.
- Dependencies, risks, study notes: file exists mainly for LL debug support. Compat coverage is intentionally incomplete per comment.

## `sources/bpf-next/arch/arm/mach-bcm/brcmstb.c`
- Purpose and role: Broadcom STB machine descriptor and shared debug-macro state.
- Key symbols/config: global `brcmstb_uart_config[3]` in `.data`, compat list `"brcm,bcm7445"` / `"brcm,brcmstb"`.
- Dependencies, risks, study notes: the `.data` placement is deliberate so early debug state reinitializes on each boot.

## `sources/bpf-next/arch/arm/mach-bcm/kona_l2_cache.c`
- Purpose and role: enables Broadcom Kona L2 cache through secure monitor, then initializes Linux `l2x0`.
- Key symbols/config: `kona_l2_cache_init()`, `bcm_kona_smc_init()`, `bcm_kona_smc(SSAPI_ENABLE_L2_CACHE, ...)`, `l2x0_of_init(0, ~0)`.
- Dependencies, risks, study notes: secure monitor must turn L2 on before Linux attaches to it. Failure paths are soft and log-only, so cache setup can silently degrade performance without blocking boot.

## `sources/bpf-next/arch/arm/mach-bcm/kona_l2_cache.h`
- Purpose and role: conditional declaration/shim for Kona L2 init.
- Key symbols/config: real prototype under `CONFIG_ARCH_BCM_MOBILE_L2_CACHE`, no-op macro otherwise.
- Dependencies, risks, study notes: simplifies board files by avoiding `#ifdef` noise.

## `sources/bpf-next/arch/arm/mach-bcm/platsmp-brcmstb.c`
- Purpose and role: Broadcom STB SMP and CPU hotplug implementation using syscon-like CPU power/reset/HIF controller blocks.
- Key symbols/config: power-zone bit definitions, `brcmstb_cpu_ctrl_setup()`, `brcmstb_boot_secondary()`, hotplug helpers `brcmstb_cpu_die/kill()`, and `CPU_METHOD_OF_DECLARE(... "brcm,brahma-b15" ...)`.
- Dependencies, risks, study notes: this code assumes DT properties `syscon-cpu` and `syscon-cont` with indexed offsets, plus non-coherent per-CPU software state for hotplug. Power sequencing is complex and panics on timeout, so hardware/DT mismatches are severe.

## `sources/bpf-next/arch/arm/mach-bcm/platsmp.c`
- Purpose and role: shared Broadcom SMP bringup for multiple families: Kona mobile, BCM23550, NSP, BCM2836-class.
- Key symbols/config: `scu_a9_enable()`, `kona_boot_secondary()`, `bcm23550_boot_secondary()`, `nsp_boot_secondary()`, `bcm2836_boot_secondary()`, plus multiple `CPU_METHOD_OF_DECLARE()` registrations.
- Dependencies, risks, study notes: several distinct wakeup mechanisms coexist here: encoded boot register + `sev`, CDC command block, ROM LUT write + IPI, and mailbox register write. Study the DT property `secondary-boot-reg` because it is the key per-CPU contract for the Kona/NSP paths.

## `sources/bpf-next/arch/arm/mach-bcm/platsmp.h`
- Purpose and role: exposes `bcm2836_smp_ops`.
- Key symbols/config: `extern const struct smp_operations bcm2836_smp_ops;`
- Dependencies, risks, study notes: used by BCM2835/BCM2711 descriptors.

## `sources/bpf-next/arch/arm/mach-berlin/Kconfig`
- Purpose and role: Marvell Berlin architecture menu.
- Key symbols/config: `ARCH_BERLIN` plus SoC variants `MACH_BERLIN_BG2`, `BG2CD`, `BG2Q`; selects IRQ, timer, pinctrl, reset, and L2/SCU features per variant.
- Dependencies, risks, study notes: SMP capability and cache controller choice vary by sub-SoC.

## `sources/bpf-next/arch/arm/mach-berlin/Makefile`
- Purpose and role: build wiring for Berlin.
- Key symbols/config: always builds `berlin.o`; under SMP builds `headsmp.o` and `platsmp.o`.
- Dependencies, risks, study notes: `headsmp.S` and `platsmp.c` together define the reset-vector-based bringup ABI.

## `sources/bpf-next/arch/arm/mach-berlin/berlin.c`
- Purpose and role: DT machine descriptor for Marvell Berlin.
- Key symbols/config: `berlin_dt_compat`, hardcoded PL310/Tauros L2 aux value/mask.
- Dependencies, risks, study notes: comment notes historical dependence on DT L2CC probing; no runtime init here.

## `sources/bpf-next/arch/arm/mach-berlin/headsmp.S`
- Purpose and role: exports `boot_inst`, the reset-vector instruction secondary CPUs execute after reset.
- Key symbols/config: `boot_inst: ldr pc, [pc, #140]`.
- Dependencies, risks, study notes: `platsmp.c` writes this instruction into the exception vector and populates the software reset address it dereferences. This is a minimal but strict ABI between assembly and C.

## `sources/bpf-next/arch/arm/mach-berlin/platsmp.c`
- Purpose and role: Berlin SMP/hotplug using SCU enablement, vector-page patching, and per-CPU reset control.
- Key symbols/config: `berlin_smp_prepare_cpus()`, `berlin_boot_secondary()`, `berlin_perform_reset_cpu()`, optional hotplug hooks, and `CPU_METHOD_OF_DECLARE(... "marvell,berlin-smp" ...)`.
- Dependencies, risks, study notes: depends on mapping VECTORS_BASE and on `"marvell,berlin-cpu-ctrl"` DT node. Writing live exception vectors is delicate; verify the reset vector and `SW_RESET_ADDR` semantics together with `headsmp.S`.

## `sources/bpf-next/arch/arm/mach-clps711x/Kconfig`
- Purpose and role: enables Cirrus Logic CLPS711X DT support.
- Key symbols/config: `ARCH_CLPS711X`, ARM720T, timer, gpiolib, syscon, OF IRQ.
- Dependencies, risks, study notes: little-endian ARMv4T only; very small platform surface.

## `sources/bpf-next/arch/arm/mach-clps711x/Makefile`
- Purpose and role: builds the DT board file.
- Key symbols/config: `obj-y += board-dt.o`.
- Dependencies, risks, study notes: no optional subcomponents.

## `sources/bpf-next/arch/arm/mach-clps711x/board-dt.c`
- Purpose and role: CLPS711X DT machine bringup with static IO mapping, ID harvesting, cpuidle resource registration, and restart.
- Key symbols/config: fixed mapping at `0xfeff4000`, register offsets for `UNIQID`/`RANDID*`/`SYSFLG1`, `clps711x_init()`, `clps711x_restart()`, and `clps711x_cpuidle_res`.
- Dependencies, risks, study notes: reads hardware IDs directly from the fixed map and feeds them into entropy/system identity. Restart is just `soft_restart(0)`, so board-specific reset hardware is not used here.

## `sources/bpf-next/arch/arm/mach-davinci/Kconfig`
- Purpose and role: TI DaVinci architecture menu with DA850 support, muxing, and PM-domain integration.
- Key symbols/config: `ARCH_DAVINCI`, `ARCH_DAVINCI_DA850`, `DAVINCI_MUX`, debug/warning toggles, and PM-related selects (`PM_GENERIC_DOMAINS`, `REGMAP_MMIO`, `RESET_CONTROLLER`).
- Dependencies, risks, study notes: most visible code only supports DA850/DA8xx paths; mux code can be compiled out if bootloader configures pins.

## `sources/bpf-next/arch/arm/mach-davinci/Makefile`
- Purpose and role: build graph for common DaVinci, DA850, mux, PM, and SRAM support.
- Key symbols/config: always builds `common.o sram.o devices-da8xx.o da8xx-dt.o`; optional `mux.o`, `da850.o`, `pdata-quirks.o`, `pm_domain.o`, and suspend objects `pm.o sleep.o`.
- Dependencies, risks, study notes: suspend assembly only appears when both clocks exist and `CONFIG_SUSPEND=y`.

## `sources/bpf-next/arch/arm/mach-davinci/clock.h`
- Purpose and role: PLL register offsets and timing constants used by C and assembly PM code.
- Key symbols/config: `PLLCTL`, `PLLM`, `PLLDIV*`, enable/reset bits, and delay constants `PLL_BYPASS_TIME`, `PLL_RESET_TIME`, `PLL_LOCK_TIME`.
- Dependencies, risks, study notes: included by `pm.c` and `sleep.S`; these timing constants encode hardware assumptions from OMAP-L138 docs.

## `sources/bpf-next/arch/arm/mach-davinci/common.c`
- Purpose and role: common early SoC initialization for DaVinci, including JTAG ID-based CPU detection and late cpufreq init.
- Key symbols/config: global `davinci_soc_info`, `davinci_init_id()`, `davinci_common_init()`, `davinci_init_late()`.
- Dependencies, risks, study notes: early ID read requires IO mapping and explicit TLB/cache flushes before calling `davinci_init_id()`. This file underpins `cpu_is_*` style runtime detection via populated `davinci_soc_info`.

## `sources/bpf-next/arch/arm/mach-davinci/common.h`
- Purpose and role: central SoC-description structure and common helper declarations.
- Key symbols/config: `struct davinci_soc_info`, `DAVINCI_INTC_IRQ()`, `davinci_common_init()`, `davinci_pm_init()`, `pdata_quirks_init()`, `SRAM_SIZE`.
- Dependencies, risks, study notes: many subsystems read physical bases from `davinci_soc_info`; mis-population there corrupts later ioremap users.

## `sources/bpf-next/arch/arm/mach-davinci/cputype.h`
- Purpose and role: defines JTAG-ID match structure and DA850 CPU ID constant.
- Key symbols/config: `struct davinci_id`, `DAVINCI_CPU_ID_DA850`.
- Dependencies, risks, study notes: runtime matching is implemented in `common.c`; this header is mostly shared metadata.

## `sources/bpf-next/arch/arm/mach-davinci/da850.c`
- Purpose and role: DA850/OMAP-L138 SoC-specific setup, especially pinmux tables, IO map descriptors, JTAG IDs, and VPIF platform devices.
- Key symbols/config: huge `da850_pins[]` table under `CONFIG_DAVINCI_MUX`, `da850_io_desc`, `da850_ids`, VPIF display/capture `platform_device`s, `davinci_soc_info_da850`, and `da850_init()`.
- Dependencies, risks, study notes: pinmux indices must match `enum davinci_da850_index` in `mux.h`; this is effectively board/SoC ABI for legacy non-DT driver setup. `da850_init()` also ioremaps `SYSCFG0/1` globals used by PM and other helpers.

## `sources/bpf-next/arch/arm/mach-davinci/da8xx-dt.c`
- Purpose and role: DA850 DT machine descriptor and machine init hook.
- Key symbols/config: `da850_init_machine()` calls `davinci_pm_init()` then `pdata_quirks_init()`, compat list includes board and generic DA850 strings.
- Dependencies, risks, study notes: legacy platform-data quirks are intentionally applied even on DT systems for VPIF use cases.

## `sources/bpf-next/arch/arm/mach-davinci/da8xx.h`
- Purpose and role: DA8xx/DA850 register map and exported helpers.
- Key symbols/config: physical/virtual base definitions for SYSCFG, PSC, timers, GPIO, EMIF, RAM, and helper prototypes like `da8xx_get_mem_ctlr()`.
- Dependencies, risks, study notes: widely included. Several macros depend on runtime-mapped globals `da8xx_syscfg0_base`/`da8xx_syscfg1_base`.

## `sources/bpf-next/arch/arm/mach-davinci/ddr2.h`
- Purpose and role: minimal DDR2 controller suspend bits for assembly PM path.
- Key symbols/config: `DDR2_SDRCR_OFFSET`, `DDR2_SRPD_BIT`, `DDR2_MCLKSTOPEN_BIT`, `DDR2_LPMODEN_BIT`.
- Dependencies, risks, study notes: consumed by `sleep.S`; these bits are part of the low-level deep-sleep DDR handoff.

## `sources/bpf-next/arch/arm/mach-davinci/devices-da8xx.c`
- Purpose and role: holds shared DA8xx device-related globals and lazy DDR2 controller mapping.
- Key symbols/config: global `da8xx_syscfg0_base`, `da8xx_syscfg1_base`, `da8xx_get_mem_ctlr()`, and many base-address constants.
- Dependencies, risks, study notes: visible subset only exposes the DDR2 mapping helper used by PM. The mapping is cached globally and warns on failure.

## `sources/bpf-next/arch/arm/mach-davinci/hardware.h`
- Purpose and role: family-wide IO mapping macros.
- Key symbols/config: `IO_PHYS`, `IO_OFFSET`, `IO_SIZE`, `IO_VIRT`, `IO_ADDRESS()`.
- Dependencies, risks, study notes: used to build static map descriptors and virtual aliases across DaVinci code.

## `sources/bpf-next/arch/arm/mach-davinci/irqs.h`
- Purpose and role: interrupt numbering for DA8xx/DA850.
- Key symbols/config: `IRQ_DA8XX_*` and `IRQ_DA850_*`, plus `DA850_N_CP_INTC_IRQ`.
- Dependencies, risks, study notes: driver/platform-device resources in this subset reference these symbolic IRQs directly.

## `sources/bpf-next/arch/arm/mach-davinci/mux.c`
- Purpose and role: runtime pinmux programming helper for legacy DaVinci boards.
- Key symbols/config: `davinci_cfg_reg()`, lazy `ioremap()` of `pinmux_base`, `mux_spin_lock`, optional warnings/debug logging.
- Dependencies, risks, study notes: depends on `davinci_soc_info.pinmux_*` tables populated by SoC init. It updates registers with raw MMIO and no refcounting/unmap; acceptable for permanent pinmux state.

## `sources/bpf-next/arch/arm/mach-davinci/mux.h`
- Purpose and role: pinmux table schema, DA850 pin index enum, and helper macros for generating table entries.
- Key symbols/config: `struct mux_config`, `enum davinci_da850_index`, `MUX_CFG`, `INT_CFG`, `EVT_CFG`, `davinci_cfg_reg()` declaration/no-op stub.
- Dependencies, risks, study notes: enum ordering must align with `da850_pins[]` designated initializers; this is an internal ABI for mux consumers.

## `sources/bpf-next/arch/arm/mach-davinci/pdata-quirks.c`
- Purpose and role: applies legacy `platform_data` registrations for VPIF capture/display on selected DA850 DT boards.
- Key symbols/config: `pdata_init` table, TVP5146 and ADV7343 platform data, VPIF capture/display configs, `pdata_quirks_init()`.
- Dependencies, risks, study notes: this bridges old media drivers that still need board data despite DT boot. Behavior is board-compatible-string-driven and easy to miss when debugging media probe differences between `ti,da850-lcdk` and `ti,da850-evm`.

## `sources/bpf-next/arch/arm/mach-davinci/pm.c`
- Purpose and role: high-level DaVinci suspend-to-RAM orchestration for DA850.
- Key symbols/config: `struct davinci_pm_config pm_config`, `davinci_pm_suspend()`, `davinci_pm_enter()`, `davinci_pm_init()`, and SRAM relocation via `sram_alloc()`/`davinci_sram_push()`.
- Dependencies, risks, study notes: depends on muxing RTC alarm wakeup, mapped DDR/PLL/PSC bases, and the `davinci_cpu_suspend` SRAM stub from `sleep.S`. The PM config struct layout is assembly ABI and must stay in sync with `sleep.S`.

## `sources/bpf-next/arch/arm/mach-davinci/pm.h`
- Purpose and role: PM assembly/C shared config structure and suspend stub declarations.
- Key symbols/config: `struct davinci_pm_config`, commentary warning that `sleep.S` assumes member order, `davinci_cpu_suspend` and size symbols.
- Dependencies, risks, study notes: field reordering would break suspend instantly; this is the critical ABI header for deep sleep.

## `sources/bpf-next/arch/arm/mach-davinci/pm_domain.c`
- Purpose and role: runtime PM domain fallback for non-DT/platform-bus devices.
- Key symbols/config: `davinci_pm_domain`, `platform_bus_notifier`, `davinci_pm_runtime_init()` with `core_initcall`.
- Dependencies, risks, study notes: if DT is populated it does nothing, expecting genpd/DT to handle PM; otherwise it installs `pm_clk` integration on `platform_bus_type`.

## `sources/bpf-next/arch/arm/mach-davinci/psc.h`
- Purpose and role: PSC domain/module IDs, register offsets, and state bit definitions.
- Key symbols/config: `DA8XX_LPSC*`, `PTCMD/PTSTAT/MDSTAT/MDCTL`, and PSC state constants.
- Dependencies, risks, study notes: consumed by suspend assembly and likely other power code outside this subset. These constants encode hardware control-state machine semantics.

## `sources/bpf-next/arch/arm/mach-davinci/sleep.S`
- Purpose and role: SRAM-resident DA850 deep-sleep entry/exit stub that handles DDR self-refresh, DDR PSC disable/enable, DDR PLL sequencing, and deep-sleep register toggle.
- Key symbols/config: `davinci_cpu_suspend`, helper `davinci_ddr_psc_config`, use of `DDR2_*`, `PLL_*`, `DEEPSLEEP_SLEEPENABLE_BIT`, and `CACHE_FLUSH` indirection.
- Dependencies, risks, study notes: register assumptions are documented in comments and derive from `struct davinci_pm_config` layout. This code is highly sequence-sensitive and assumes fixed oscillator/PLL timing conversions.

## `sources/bpf-next/arch/arm/mach-davinci/sram.c`
- Purpose and role: simple SRAM allocator backed by `gen_pool`.
- Key symbols/config: `sram_get_gen_pool()`, `sram_alloc()`, `sram_free()`, `sram_init()` with `core_initcall`.
- Dependencies, risks, study notes: pool location comes from `davinci_soc_info.sram_dma/sram_len`. PM code depends on this allocator for copying suspend stubs into SRAM.

## `sources/bpf-next/arch/arm/mach-davinci/sram.h`
- Purpose and role: public SRAM allocator interface and constants.
- Key symbols/config: `SRAM_GRANULARITY`, `sram_alloc/free`, `sram_get_gen_pool`.
- Dependencies, risks, study notes: API returns CPU virtual address plus optional DMA address; callers must know whether SRAM is DMA-capable.

## `sources/bpf-next/arch/arm/mach-digicolor/Kconfig`
- Purpose and role: enables Conexant Digicolor support.
- Key symbols/config: `ARCH_DIGICOLOR` selecting timer, IRQ chip, GPIO, syscon, and pinctrl.
- Dependencies, risks, study notes: minimal architecture toggle; visible code only provides DT match.

## `sources/bpf-next/arch/arm/mach-digicolor/Makefile`
- Purpose and role: builds `digicolor.o` when enabled.
- Key symbols/config: `obj-$(CONFIG_ARCH_DIGICOLOR) += digicolor.o`.
- Dependencies, risks, study notes: no optional pieces.

## `sources/bpf-next/arch/arm/mach-digicolor/digicolor.c`
- Purpose and role: Digicolor machine descriptor.
- Key symbols/config: `digicolor_dt_compat` with `"cnxt,cx92755"`.
- Dependencies, risks, study notes: pure DT match registration.

## `sources/bpf-next/arch/arm/mach-dove/Kconfig`
- Purpose and role: Marvell Dove architecture menu, including legacy board support.
- Key symbols/config: `ARCH_DOVE`, `DOVE_LEGACY`, and `MACH_CM_A510`; selects MVEBU MBUS, Orion legacy platform support, pinctrl, PM domains, and optional PCI quirks.
- Dependencies, risks, study notes: visible code mixes DT-ish SoC code with legacy machine files like `cm-a510.c`.

## `sources/bpf-next/arch/arm/mach-dove/Makefile`
- Purpose and role: build wiring for Dove common, legacy IRQ/MPP, PCIe, and board code.
- Key symbols/config: always `common.o`; conditional `irq.o mpp.o pcie.o cm-a510.o`.
- Dependencies, risks, study notes: `ccflags-y` points at `plat-orion` headers, underscoring dependence on shared Orion platform code.

## `sources/bpf-next/arch/arm/mach-dove/bridge-regs.h`
- Purpose and role: register map for the Dove MBus-L to MBus bridge, IRQ block, reset, and timer base.
- Key symbols/config: `CPU_CONTROL`, `RSTOUTn_MASK`, `SYSTEM_SOFT_RESET`, IRQ mask/cause offsets, `POWER_MANAGEMENT`, `TIMER_*`.
- Dependencies, risks, study notes: heavily used by `common.c`, `irq.c`, and reset/watchdog paths. This file is the MMIO contract for several subsystems.

## `sources/bpf-next/arch/arm/mach-dove/cm-a510.c`
- Purpose and role: legacy machine file for CompuLab CM-A510 board.
- Key symbols/config: Ethernet/SATA platform data, SPI flash board info, `cm_a510_pci_init()` calling `dove_pcie_init(1, 1)`, and `cm_a510_init()` invoking a sequence of Dove peripheral init helpers.
- Dependencies, risks, study notes: board file style with hardcoded non-DT device registration. Peripheral bringup order matters because `dove_init()` provides common clocks/MBUS/PMU state first.

## `sources/bpf-next/arch/arm/mach-dove/common.c`
- Purpose and role: main Dove SoC support: static maps, clock tree/gating, peripheral init helpers, timers, MBUS windows, PMU domain init, watchdog device, and restart.
- Key symbols/config: `dove_map_io()`, `dove_clk_init()`, many `dove_*_init()` device helpers, `dove_setup_cpu_wins()`, `dove_init()`, `dove_restart()`, plus PMU domain descriptors.
- Dependencies, risks, study notes: depends heavily on `plat-orion` and MVEBU MBUS helpers. This file is the integration hub; study clock registration, MBUS window setup, and which peripherals are platform devices versus `orion_*` registrations.

## `sources/bpf-next/arch/arm/mach-dove/common.h`
- Purpose and role: public Dove init helper declarations.
- Key symbols/config: prototypes for map/init/IRQ/restart and all peripheral init functions.
- Dependencies, risks, study notes: shared between legacy board files and SoC helpers.

## `sources/bpf-next/arch/arm/mach-dove/dove.h`
- Purpose and role: Dove address map and MMIO base definitions.
- Key symbols/config: phys/virt bases for SB/NB registers, PCIe windows, USB, XOR, GE, SATA, UART/I2C/SPI, PMU, RTC, GPIO/MPP, memory controller, etc.
- Dependencies, risks, study notes: foundational header across the Dove subset. Many macros mix physical and already-mapped virtual bases; callers must use the right form.

## `sources/bpf-next/arch/arm/mach-dove/irq.c`
- Purpose and role: legacy Dove IRQ controller and GPIO IRQ setup.
- Key symbols/config: `dove_legacy_handle_irq()`, `dove_init_irq()`, GPIO IRQ group arrays, and use of `orion_irq_init()` / `orion_gpio_init()`.
- Dependencies, risks, study notes: it manually reads low/high cause+mask registers and dispatches the highest set bit. This is legacy non-GIC interrupt handling tied to `bridge-regs.h`.

## `sources/bpf-next/arch/arm/mach-dove/irqs.h`
- Purpose and role: IRQ numbering for Dove bridge, peripherals, GPIO banks, and PMU sub-IRQs.
- Key symbols/config: `IRQ_DOVE_*`, `IRQ_DOVE_GPIO_START`, `IRQ_DOVE_PMU_START`, `DOVE_NR_IRQS`.
- Dependencies, risks, study notes: used throughout common/board/PCIe/IRQ code for resource and dispatch setup.

## `sources/bpf-next/arch/arm/mach-dove/mpp.c`
- Purpose and role: configures multi-purpose pins/groups for Dove beyond the base Orion MPP block.
- Key symbols/config: `dove_mpp_conf()`, group descriptors, GPIO validity setup, AU1/NFC special-group configuration, and debug register dumps.
- Dependencies, risks, study notes: depends on `plat/orion-gpio` and direct writes to several Dove-specific control registers. The AU1 group is notably nonuniform and encoded across multiple registers, which is easy to misread.

## `sources/bpf-next/arch/arm/mach-dove/mpp.h`
- Purpose and role: encodes Dove MPP pin/group options and the public `dove_mpp_conf()` API.
- Key symbols/config: `MPP()` encoding macro, per-pin function macros `MPP0_*` etc., group enums/constants, and special group mode definitions for AU1/NFC.
- Dependencies, risks, study notes: this is compile-time configuration data for legacy board files; selection values must match hardware mux encodings.

## `sources/bpf-next/arch/arm/mach-dove/pcie.c`
- Purpose and role: legacy PCIe host controller support for Dove, including resource setup, config-space access, IRQ mapping, and port discovery.
- Key symbols/config: `struct pcie_port`, `dove_pcie_setup()`, `pcie_rd_conf()/wr_conf()`, `rc_pci_fixup()`, `dove_pcie_init()`.
- Dependencies, risks, study notes: depends on shared Orion PCIe helpers and hardcoded MBUS windows from `common.c`. Root complex fixup clears BARs/class to stop Linux from misinterpreting the RC as a device.

## `sources/bpf-next/arch/arm/mach-dove/pm.h`
- Purpose and role: Dove PMU/clock-gating register definitions.
- Key symbols/config: `CLOCK_GATING_CONTROL` bit indices/masks, `PMU_INTERRUPT_CAUSE`, reset/power/isolation masks for video/GPU domains.
- Dependencies, risks, study notes: used by clock and PMU-domain code in `common.c`; values are low-level hardware ABI.

## `sources/bpf-next/arch/arm/mach-ep93xx/Kconfig`
- Purpose and role: EP93xx architecture menu with several legacy board selections.
- Key symbols/config: `ARCH_EP93XX`, required ARM920T/VIC/common clock options, and boards like `MACH_TS72XX`, `MACH_EDB93XX`, `MACH_VISION_EP9307`.
- Dependencies, risks, study notes: visible subset contains only configuration, but it shows strong legacy-boot dependence (`ATAGS`, appended DTB compatibility).

## `sources/bpf-next/arch/arm/mach-exynos/Kconfig`
- Purpose and role: Samsung Exynos architecture menu for Exynos3/4/5 and specific SoCs, plus PM/SMP/MCPM feature selection.
- Key symbols/config: `ARCH_EXYNOS`, `ARCH_EXYNOS3/4/5`, SoC toggles (`SOC_EXYNOS3250`, `SOC_EXYNOS5420`, etc.), `EXYNOS_MCPM`, `EXYNOS_CPU_SUSPEND`.
- Dependencies, risks, study notes: Kconfig decides whether suspend assembly (`sleep.o`, `pm.o`, `suspend.o`) and SMP/MCPM code are built. PM behavior differs materially by SoC family.

## `sources/bpf-next/arch/arm/mach-exynos/Makefile`
- Purpose and role: build composition for Exynos base, secure monitor wrappers, PM, suspend, and SMP/MCPM.
- Key symbols/config: always `exynos.o exynos-smc.o firmware.o`; optional `pm.o sleep.o`, `suspend.o`, `platsmp.o headsmp.o`, `mcpm-exynos.o`.
- Dependencies, risks, study notes: `mcpm-exynos.o` is forced to `-march=armv7-a`, hinting at low-level CPU-control code outside this subset.

## `sources/bpf-next/arch/arm/mach-exynos/common.h`
- Purpose and role: main Exynos SoC-identification and PM/SMP interface header.
- Key symbols/config: SoC ID/mask constants, `soc_is_exynos*()` helpers, firmware/boot-flag constants, exported PM/SMP functions, global base pointers (`sysram_*`, `pmu_base_addr`), and raw PMU accessors.
- Dependencies, risks, study notes: this header is the coordination point between machine code, firmware, PM, and SMP subsystems. Many declarations expose cross-file ABIs not visible here; the ID helpers are compile-time gated by Kconfig.

## `sources/bpf-next/arch/arm/mach-exynos/exynos-smc.S`
- Purpose and role: thin assembly wrapper issuing an Exynos secure monitor call.
- Key symbols/config: `ENTRY(exynos_smc)`, saves `r4-r11, lr`, does `dsb`, then `smc #0`.
- Dependencies, risks, study notes: pure firmware ABI shim. Calling convention is documented in the comment; correctness depends on C callers supplying the expected register arguments.
