## `sources/bpf-next/arch/arm/mach-spear/spear320.c`
- Purpose: SPEAr320 machine description that binds DT-compatible boards to shared SPEAr3xx setup, DMA channel tables, AMBA auxdata, and extra static MMIO mapping.
- Important symbols: `spear320_dma_info` enumerates PL08x slave channel names/signals; `spear320_ssp_data` and `spear320_uart_data` attach DMA parameters to PL022/PL011 instances; `spear320_auxdata_lookup` injects platform data into DT-created devices.
- Dependencies/integration: mutates shared `pl080_plat_data` from `spear3xx.c`, uses `pl08x_filter_id`, shared `pl022_plat_data`, `spear3xx_map_io()`, `spear3xx_timer_init()`, and registers the machine via `DT_MACHINE_START`.
- Risks/study notes: platform data is global and patched at boot, so ordering matters; DMA channel names must match consumers exactly; `spear320_map_io()` depends on the extra `VA_SPEAR320_SOC_CONFIG_BASE` mapping existing before common clock/timer setup.

## `sources/bpf-next/arch/arm/mach-spear/spear3xx.c`
- Purpose: common SPEAr3xx support for base SSP/DMA platform data, static IO mappings, and timer clock parent configuration.
- Important symbols: exported globals `pl022_plat_data` and `pl080_plat_data`; `spear3xx_io_desc` defines two 16 MiB device windows; `spear3xx_timer_init()` initializes clocks and then calls `spear_setup_of_timer()`.
- Dependencies/integration: depends on external clock framework (`spear3xx_clk_init`, `clk_get_sys`, `clk_set_parent`) and PL080 signal helpers from local `pl080.h`.
- Risks/study notes: timer init hard-fails with `BUG()` if required clocks are absent; uses fixed parent `"pll3_clk"` string, so DT/clock naming mismatches are fatal.

## `sources/bpf-next/arch/arm/mach-spear/spear6xx.c`
- Purpose: common SPEAr6xx board file providing DMA mux/channel topology, IO mappings, timer/clock setup, and a DT machine entry for SPEAr600.
- Important symbols: `spear600_dma_info` is a large PL08x mux map across mux values 0/1/2; `spear6xx_pl080_plat_data` embeds that map; `spear6xx_auxdata_lookup` injects DMA platform data for the PL080 node.
- Dependencies/integration: mirrors SPEAr3xx flow but uses `spear6xx_clk_init()`, `spear6xx_map_io()`, and `of_platform_default_populate()` inside `spear600_dt_init()`.
- Risks/study notes: the DMA map is dense and string-driven, so misnamed client channels would silently break DMA selection; timer init also `BUG()`s on missing clocks.

## `sources/bpf-next/arch/arm/mach-spear/time.c`
- Purpose: GPT-based clocksource/clockevent implementation for SPEAr timer hardware discovered from DT.
- Important symbols: register macros `CR/IR/LOAD/COUNT`; global `gpt_base`/`gpt_clk`; `clkevt` clockevent device; `spear_setup_of_timer()` locates `"st,spear-timer"`, maps IRQ/MMIO, enables the clock, and initializes both clockevent and clocksource.
- Dependencies/integration: uses generic Linux clocksource/clockevents APIs, `clk_get_sys("gpt0")`, OF IRQ/address parsing, and is called from SPEAr machine timer init.
- Risks/study notes: no devm/teardown path because this is early platform code; prescaler math is encoded as shifts of the prescaler enum values, so hardware encoding assumptions are critical; failures mostly log and return, leaving the platform without a timer.

## `sources/bpf-next/arch/arm/mach-sti/Kconfig`
- Purpose: Kconfig entry for STMicroelectronics STi consumer-electronics SoCs.
- Important symbols/config: `ARCH_STI` selects GIC, global timer, ST IRQ chip, pinctrl, reset-controller support, and multiple ARM errata; `SOC_STIH407` adds STiH407-family enablement and selects `STIH407_RESET`.
- Dependencies/integration: gated by `ARCH_MULTI_V7`; intended for DT-only discovery per help text.
- Risks/study notes: most behavior is compile-time selection only; runtime platform logic lives in `board-dt.c` and SMP code.

## `sources/bpf-next/arch/arm/mach-sti/Makefile`
- Purpose: build wiring for STi ARM machine support.
- Important symbols/config: always builds `board-dt.o` under `CONFIG_ARCH_STI`; builds `platsmp.o` only with `CONFIG_SMP`.
- Dependencies/integration: this file is the only link-time path to STi DT registration and SMP hooks.
- Risks/study notes: no per-SoC object split here, so DT match tables drive runtime differentiation.

## `sources/bpf-next/arch/arm/mach-sti/board-dt.c`
- Purpose: DT machine descriptor for STiH407/410/418 boards.
- Important symbols: `stih41x_dt_match[]` DT compatibles; `DT_MACHINE_START(STM, ...)` configures L2C aux bits and `smp_ops(sti_smp_ops)`.
- Dependencies/integration: relies on `sti_smp_ops` from local SMP support and ARM L2X0 constants.
- Risks/study notes: this file is intentionally minimal; all board discovery is DT-only and any SMP bring-up problems trace into `platsmp.c`.

## `sources/bpf-next/arch/arm/mach-sti/platsmp.c`
- Purpose: STi SMP bring-up code using firmware-held secondary CPUs that poll a release address.
- Important symbols: `cpu_strt_ptr` is the release mailbox; `sti_boot_secondary()` writes `secondary_startup` physical address there and flushes it; `sti_smp_prepare_cpus()` enables the SCU and maps each CPU node’s `cpu-release-addr`.
- Dependencies/integration: depends on DT CPU nodes, optional `"arm,cortex-a9-scu"`, `memblock_is_memory()` to choose `ioremap()` vs `phys_to_virt()`, and exports `sti_smp_ops`.
- Risks/study notes: `cpu_strt_ptr` is overwritten while iterating possible CPUs, so only the last discovered release address is retained; missing `cpu-release-addr` only logs an error and leaves that CPU unusable.

## `sources/bpf-next/arch/arm/mach-sti/smp.h`
- Purpose: local SMP declarations for STi machine code.
- Important symbols: extern `sti_smp_ops`; declaration for `sti_secondary_startup()`.
- Dependencies/integration: included by board and SMP implementation.
- Risks/study notes: `sti_secondary_startup()` is declared here but not shown in this subset.

## `sources/bpf-next/arch/arm/mach-stm32/Kconfig`
- Purpose: Kconfig root for STM32 ARMv7-M and ARMv7-A families.
- Important symbols/config: `ARCH_STM32` selects timer, pinctrl, reset, firewall, AMBA, and PSCI/GIC/arch timer pieces depending on sub-arch; per-family booleans include `MACH_STM32F429`...`MACH_STM32MP13`.
- Dependencies/integration: split between `ARM_SINGLE_ARMV7M` and `ARCH_MULTI_V7`.
- Risks/study notes: most machine behavior is DT-driven; this file mainly controls build eligibility and prerequisite subsystems.

## `sources/bpf-next/arch/arm/mach-stm32/Makefile`
- Purpose: build rule for STM32 machine support.
- Important symbols/config: always links `board-dt.o`.
- Dependencies/integration: no separate SMP or PM objects in this subset.
- Risks/study notes: runtime differentiation is entirely via DT compat matching.

## `sources/bpf-next/arch/arm/mach-stm32/board-dt.c`
- Purpose: DT machine descriptor covering multiple STM32 MCU/MPU compatibles.
- Important symbols: `stm32_compat[]`; `DT_MACHINE_START(STM32DT, ...)`; `restart = armv7m_restart` only for single-core ARMv7-M builds.
- Dependencies/integration: depends on generic DT platform code and optional ARMv7-M restart helper.
- Risks/study notes: this file is intentionally thin; per-SoC behavior must come from drivers and DT, not from machine-specific runtime logic here.

## `sources/bpf-next/arch/arm/mach-sunxi/Kconfig`
- Purpose: Kconfig for Allwinner ARM SoCs across ARMv5 and ARMv7 families.
- Important symbols/config: `ARCH_SUNXI` selects reset, GPIO, pinctrl, OPP, timers; per-family `MACH_SUN4I`...`MACH_SUN9I`; hidden `ARCH_SUNXI_MC_SMP` enables multi-cluster SMP support for sun8i/sun9i when `SMP`.
- Dependencies/integration: ties SoC families to timer/interrupt-controller selections and enables extra multi-cluster machinery.
- Risks/study notes: two SMP paths exist in this subset: simple single-cluster `platsmp.c` and complex multi-cluster `mc_smp.c`.

## `sources/bpf-next/arch/arm/mach-sunxi/Makefile`
- Purpose: build wiring for Allwinner machine objects.
- Important symbols/config: `sunxi.o` always under `ARCH_SUNXI`; multi-cluster SMP builds `mc_smp.o` and `headsmp.o`; generic SMP builds `platsmp.o`; `mc_smp.o` is forced to `-march=armv7-a`.
- Dependencies/integration: cleanly separates baseline DT support, simple SMP, and advanced multi-cluster bring-up.
- Risks/study notes: multiple SMP implementations can coexist at build time, so DT enable-method selection determines runtime path.

## `sources/bpf-next/arch/arm/mach-sunxi/headsmp.S`
- Purpose: low-level trampolines for multi-cluster sunxi secondary boot and resume.
- Important symbols: `sunxi_mc_smp_cluster_cache_enable` conditionally applies Cortex-A15-specific ACTLR/L2ACTLR/L2CTRL tuning, checks `sunxi_mc_smp_first_comer`, and optionally jumps to `cci_enable_port_for_self`; `sunxi_mc_smp_secondary_startup` and `sunxi_mc_smp_resume` chain into generic `secondary_startup`/`cpu_resume`.
- Dependencies/integration: cooperates with `mc_smp.c`, CCI-400 code, and secure counter-offset initialization.
- Risks/study notes: this code runs very early with tight assumptions about CPU type and symbol accessibility; `sunxi_mc_smp_first_comer` must be cache-synchronized correctly from C.

## `sources/bpf-next/arch/arm/mach-sunxi/mc_smp.c`
- Purpose: advanced multi-cluster SMP, hotplug, and power sequencing for sun9i A80 and sun8i A83T using PRCM/CPUCFG/R-CPUCFG blocks plus CCI.
- Important symbols: large register macro set; global MMIO bases; per-SoC node discovery via `sunxi_mc_smp_data[]`; `sunxi_mc_smp_cpu_table` reference-counts CPUs; `sunxi_mc_smp_first_comer` coordinates early CCI enable; `sunxi_mc_smp_init()` installs `sunxi_mc_smp_smp_ops` at `early_initcall`.
- Dependencies/integration: depends on DT `enable-method`, CCI availability, suspend loopback (`cpu_suspend`/`nocache_trampoline`), and assembly entry points from `headsmp.S`.
- Risks/study notes: power sequencing is intricate and SoC-specific, including A83T bit swaps and CPU0 hotplug quirks; shared reference counts plus hotplug race handling are subtle; many failure paths only log and abort initialization, leaving fallback SMP behavior.

## `sources/bpf-next/arch/arm/mach-sunxi/platsmp.c`
- Purpose: simpler SMP bring-up for sun6i A31 and sun8i A23-class single-cluster systems.
- Important symbols: `sun6i_smp_prepare_cpus()`/`sun8i_smp_prepare_cpus()` map PRCM and CPUCFG blocks; boot paths write `secondary_startup` into `CPUCFG_PRIVATE0_REG`, manipulate reset/L1/debug bits, and power ungate CPUs.
- Dependencies/integration: published through `CPU_METHOD_OF_DECLARE` for `"allwinner,sun6i-a31"` and `"allwinner,sun8i-a23"` enable methods.
- Risks/study notes: no teardown/unmap path; if DT compatible names or register layouts diverge, boot of secondary cores fails with only basic error handling.

## `sources/bpf-next/arch/arm/mach-sunxi/sunxi.c`
- Purpose: DT machine registrations and minimal early init/timer setup for multiple Allwinner families.
- Important symbols: several `*_board_dt_compat[]` arrays; `sun6i_timer_init()` initializes OF clocks, optional reset controller, and probes timers; `sun8i_a83t_cntvoff_init()` calls `secure_cntvoff_init()` on SMP builds.
- Dependencies/integration: machine descriptors select the same common timer init for sun6i/sun8i A23/A33/A83T, while others are match-only registrations.
- Risks/study notes: the A83T special case only initializes CNTVOFF when `CONFIG_SMP`; board support remains intentionally thin.

## `sources/bpf-next/arch/arm/mach-tegra/Kconfig`
- Purpose: Kconfig root for NVIDIA Tegra ARMv7 SoCs.
- Important symbols/config: selects GIC, AMBA, PM, reset-controller, pinctrl, SOC bus, optional DMA zone, and SCU/TWD for SMP.
- Dependencies/integration: `ARCH_MULTI_V7` only; SoC-specific suboptions are referenced elsewhere.
- Risks/study notes: suspend, hotplug, and SMP complexity in this subset depends heavily on these feature selects being enabled.

## `sources/bpf-next/arch/arm/mach-tegra/Makefile`
- Purpose: link-time composition of Tegra machine support.
- Important symbols/config: always links IO/IRQ/PM/reset/sleep/tegra core objects; conditionally links SoC-specific PM helpers and SMP/hotplug objects.
- Dependencies/integration: separate assembly helpers (`reset-handler.o`, `sleep-tegra20.o`, `sleep-tegra30.o`, `sleep.o`) are foundational for suspend/hotplug paths.
- Risks/study notes: multiple SoC generations share some objects (`pm-tegra30.o` for Tegra30/114/124), so runtime chip-ID dispatch is important.

## `sources/bpf-next/arch/arm/mach-tegra/board.h`
- Purpose: local public prototypes for Tegra machine init helpers.
- Important symbols: `tegra_map_common_io()`, `tegra_init_irq()`.
- Dependencies/integration: consumed by core machine file and IRQ/IO code.
- Risks/study notes: header is intentionally narrow; most platform-private interfaces live in other headers.

## `sources/bpf-next/arch/arm/mach-tegra/common.h`
- Purpose: shared Tegra SMP/hotplug declarations.
- Important symbols: extern `tegra_smp_ops`, `tegra_cpu_kill()`, `tegra_cpu_die()`.
- Dependencies/integration: included by `tegra.c`, `platsmp.c`, `hotplug.c`.
- Risks/study notes: hides runtime chip-specific dispatch behind common hooks.

## `sources/bpf-next/arch/arm/mach-tegra/hotplug.c`
- Purpose: Tegra CPU hotplug front-end that selects the proper low-level shutdown routine and implements generic `cpu_die`/`cpu_kill`.
- Important symbols: function pointer `tegra_hotplug_shutdown`; `tegra_cpu_kill()` waits for reset then gates the CPU clock; `tegra_cpu_die()` flushes cache and calls the selected shutdown routine; `tegra_hotplug_init()` chooses Tegra20 vs Tegra30-style handler by chip ID.
- Dependencies/integration: uses SoC helpers from `soc/tegra/*`, low-level assembly shutdown routines from `sleep*.S`, and is installed via `pure_initcall`.
- Risks/study notes: `tegra_cpu_die()` `BUG()`s if the shutdown routine returns; hotplug init silently leaves the function pointer unset on unsupported chip/config combinations.

## `sources/bpf-next/arch/arm/mach-tegra/io.c`
- Purpose: static virtual mappings for major Tegra MMIO regions.
- Important symbols: `tegra_io_desc[]` maps PPSB, APB, CPU peripheral, and IRAM windows; `tegra_map_common_io()` initializes debug LL IO and installs mappings.
- Dependencies/integration: addresses come from `iomap.h`; used by the Tegra DT machine descriptor.
- Risks/study notes: all later `IO_ADDRESS()` translations assume these static windows are correct.

## `sources/bpf-next/arch/arm/mach-tegra/iomap.h`
- Purpose: central physical/virtual address map and translation macros for Tegra machine code.
- Important symbols: physical bases for IRAM, GIC, timers, clocks, PMC, EMC, CSITE; virtual windows `IO_*`; `IO_TO_VIRT()`/`IO_ADDRESS()` translate physical MMIO addresses into the static map.
- Dependencies/integration: consumed widely by C and assembly suspend/reset code.
- Risks/study notes: many low-level routines assume these constants exactly match hardware and static mappings; translation returns `NULL` outside predefined windows.

## `sources/bpf-next/arch/arm/mach-tegra/irammap.h`
- Purpose: IRAM layout definitions used by reset and suspend code.
- Important symbols: `TEGRA_IRAM_RESET_HANDLER_OFFSET/SIZE` reserve the first 1 KiB for CPU reset handling; `TEGRA_IRAM_LPx_RESUME_AREA` marks the LPx resume buffer.
- Dependencies/integration: used by reset-handler copying and LP1 resume code.
- Risks/study notes: overlap mistakes here would corrupt reset or resume trampolines.

## `sources/bpf-next/arch/arm/mach-tegra/irq.c`
- Purpose: Tegra IRQ integration helpers, notably SGI-pending checks and Tegra114 GIC CPU-PM notifier setup.
- Important symbols: `tegra_pending_sgi()` inspects `GIC_DIST_PENDING_SET`; `tegra_gic_notifier()` tweaks `GIC_CPU_CTRL` on `CPU_PM_ENTER`; `tegra_init_irq()` warns about outdated DT if ICTLR nodes are missing.
- Dependencies/integration: uses static `IO_ADDRESS()` for GIC dist access and OF lookup/iomap for Tegra114 CPU interface mapping.
- Risks/study notes: suspend/resume support depends on the DT containing expected ICTLR/GIC nodes; CPU-PM registration only exists for sleep-enabled builds.

## `sources/bpf-next/arch/arm/mach-tegra/platsmp.c`
- Purpose: Tegra SMP bring-up across Tegra20, Tegra30, Tegra114, and Tegra124 with chip-ID-specific boot flows.
- Important symbols: `tegra_cpu_init_mask` distinguishes cold vs warm boot CPUs; `tegra20_boot_secondary()`, `tegra30_boot_secondary()`, and `tegra114_boot_secondary()` encode different reset/power/clamp flows; `tegra_smp_prepare_cpus()` enables SCU when present.
- Dependencies/integration: relies on Tegra flow controller, PMC, reset, and clock helpers; exports `tegra_smp_ops` used by `tegra.c`.
- Risks/study notes: warm/cold boot behavior is highly stateful; timeouts or clamp-removal failures return errors but do not attempt recovery.

## `sources/bpf-next/arch/arm/mach-tegra/pm-tegra20.c`
- Purpose: Tegra20-specific glue that points generic PM code at Tegra20 IRAM code and sleep-finish routine.
- Important symbols: `tegra20_lp1_iram_hook()` populates `tegra_lp1_iram.start_addr/end_addr`; `tegra20_sleep_core_init()` assigns `tegra_sleep_core_finish`.
- Dependencies/integration: only used under `CONFIG_PM_SLEEP` and called by generic `pm.c`.
- Risks/study notes: correctness depends on assembly symbols from `sleep-tegra20.S`.

## `sources/bpf-next/arch/arm/mach-tegra/pm-tegra30.c`
- Purpose: Tegra30/114/124-specific PM glue analogous to the Tegra20 variant.
- Important symbols: `tegra30_lp1_iram_hook()` and `tegra30_sleep_core_init()`.
- Dependencies/integration: hooks generic `pm.c` into `sleep-tegra30.S`.
- Risks/study notes: symbol naming is Tegra30-centric even though reused by newer SoCs.

## `sources/bpf-next/arch/arm/mach-tegra/pm.c`
- Purpose: main Tegra suspend implementation covering LP2 CPU suspend and LP1 system suspend, plus suspend-mode validation and IRAM staging.
- Important symbols: global PM state (`tegra_lp1_iram`, `tegra_tear_down_cpu`, `tegra_sleep_core_finish`, `tegra_sleep_func`); `tegra_pm_enter_lp2()`; `tegra_suspend_enter()`; `tegra_pm_init_suspend()` selects mode-specific hooks and registers `platform_suspend_ops`.
- Dependencies/integration: depends on trusted-foundations firmware hooks, outer-cache operations, flow-controller/PMC helpers, low-level assembly finish functions, and IRAM mappings.
- Risks/study notes: extensive global mutable state and SoC/runtime dispatch; many paths assume CPU0 execution and may `BUG()` on impossible conditions; LP1 support is downgraded to LP2 if IRAM resources cannot be prepared.

## `sources/bpf-next/arch/arm/mach-tegra/pm.h`
- Purpose: PM-private declarations shared across Tegra PM C files.
- Important symbols: `struct tegra_lp1_iram`; extern hooks `tegra_lp1_iram`, `tegra_sleep_core_finish`, `tegra_tear_down_cpu`; SoC-specific init prototypes.
- Dependencies/integration: used by `pm.c`, `pm-tegra20.c`, and `pm-tegra30.c`.
- Risks/study notes: mostly glue; actual behavior is defined in assembly and generic PM code.

## `sources/bpf-next/arch/arm/mach-tegra/reset-handler.S`
- Purpose: CPU reset dispatcher and resume trampoline copied into IRAM, handling secondary boot, LP1/LP2 resume, unexpected resets, and some CPU errata setup.
- Important symbols: `tegra_resume`, `tegra_resume_trusted_foundations`, `__tegra_cpu_reset_handler`, `__tegra_cpu_reset_handler_data`, and `__tegra_cpu_reset_handler_end`; data slots are indexed via `RESET_DATA(...)`.
- Dependencies/integration: tightly coupled to `reset.c`, `reset.h`, `sleep.S`, and SoC register constants in `iomap.h`; branches to `secondary_startup`, `cpu_resume`, or IRAM LP1 handler based on state bits.
- Risks/study notes: position-independent IRAM code with SoC- and CPU-specific branches is fragile; unexpected reset paths can power-gate or clock-kill CPUs and then spin forever.

## `sources/bpf-next/arch/arm/mach-tegra/reset.c`
- Purpose: initializes the Tegra CPU reset handler by copying IRAM code and programming the hardware reset vector or firmware boot address.
- Important symbols: `tegra_cpu_reset_handler_set()`, `tegra_cpu_reset_handler_enable()`, `tegra_cpu_reset_handler_init()`, and `is_enabled`.
- Dependencies/integration: writes `__tegra_cpu_reset_handler_data` entries, uses trusted-foundations presence, optional PM resume vector, and fallback direct reset-vector programming if firmware lacks `set_cpu_boot_addr`.
- Risks/study notes: hard `BUG()`s on irrecoverable setup failures; must be the sole writer of the EVP reset vector; copies code into a fixed 1 KiB IRAM reservation.

## `sources/bpf-next/arch/arm/mach-tegra/reset.h`
- Purpose: shared constants/macros for reset-handler data layout and IRAM-based state access.
- Important symbols: `TEGRA_RESET_*` indices, `RESET_DATA(x)`, `tegra_cpu_lp1_mask`, `tegra_cpu_lp2_mask`, handler offset/size macros, and `tegra_cpu_reset_handler_init()`.
- Dependencies/integration: consumed by both C and assembly reset/PM code.
- Risks/study notes: the LP1/LP2 mask macros depend on link-time symbol arithmetic and the handler being copied unchanged into IRAM.

## `sources/bpf-next/arch/arm/mach-tegra/sleep-tegra20.S`
- Purpose: Tegra20 low-level hotplug and LP0/LP1/LP2 suspend-resume assembly, including IRAM-resident SDRAM self-refresh and PLL restore sequences.
- Important symbols: `tegra20_hotplug_shutdown`, `tegra20_cpu_shutdown`, `tegra20_sleep_core_finish`, `tegra20_tear_down_cpu`, `tegra20_lp1_reset`, `tegra20_sdram_self_refresh`, and IRAM markers `tegra20_iram_start/end`.
- Dependencies/integration: used by generic PM/hotplug code through function pointers and extern symbols; relies on `sleep.h`, `reset.h`, and Tegra MMIO constants.
- Risks/study notes: many sequences assume exact DRAM/PLL register semantics and execute with MMU off from IRAM; failures generally cannot recover.

## `sources/bpf-next/arch/arm/mach-tegra/sleep-tegra30.S`
- Purpose: Tegra30/114/124 low-level suspend, hotplug, and LP1 resume assembly with broader PLL, EMC, PMC, and multi-SoC handling than the Tegra20 variant.
- Important symbols: `tegra30_hotplug_shutdown`, `tegra30_cpu_shutdown`, `tegra30_sleep_core_finish`, `tegra30_pm_secondary_cpu_suspend`, `tegra30_lp1_reset`, `tegra30_sdram_self_refresh`, and `tegra30_iram_start/end`.
- Dependencies/integration: generic PM selects these entry points via `pm-tegra30.c`; assembly uses chip-ID checks to switch between Tegra30, 114, and 124 EMC/PLL details.
- Risks/study notes: this is one of the most hardware-specific pieces in the subset; many branches depend on exact SoC IDs and EMC channel layout, so portability is low and debugging is difficult.

## `sources/bpf-next/arch/arm/mach-tegra/sleep.S`
- Purpose: shared Tegra assembly helpers for cache disable/flush, MMU shutdown, LP2 finish path, and CPU clock switching.
- Important symbols: `tegra_disable_clean_inv_dcache`, `tegra_init_l2_for_a15`, `tegra_sleep_cpu_finish`, `tegra_shut_off_mmu`, `tegra_switch_cpu_to_pllp`.
- Dependencies/integration: called from both C PM code and SoC-specific suspend/hotplug assembly.
- Risks/study notes: cache/MMU state transitions are central correctness points; `tegra_shut_off_mmu` lives in `.idmap.text` and assumes VA=PA mapping provided by `cpu_suspend`.

## `sources/bpf-next/arch/arm/mach-tegra/sleep.h`
- Purpose: shared macros/prototypes for Tegra suspend/hotplug assembly and C code.
- Important symbols: virtual-address derivations `TEGRA_*_VIRT`, scratch offsets, cache-flush flags, and assembler macros like `cpu_to_halt_reg`, `cpu_to_csr_reg`, `cpu_id`, `mov32`, `exit_smp`, `tegra_get_soc_id`.
- Dependencies/integration: included across all Tegra sleep/reset assembly.
- Risks/study notes: these address and macro definitions are foundational; any mismatch propagates into multiple critical low-level paths.

## `sources/bpf-next/arch/arm/mach-tegra/tegra.c`
- Purpose: main Tegra DT machine descriptor and higher-level machine init flow.
- Important symbols: `tegra_uart_config` debug state; `tegra_init_early()` registers trusted foundations and reset handler; `tegra_dt_init_irq()`, `tegra_dt_init()`, `tegra_dt_init_late()`; DT match table for Tegra20/30/114/124.
- Dependencies/integration: wires together IO mapping, IRQ init, OF population, PM/reset groundwork, and optional cpufreq/cpuidle platform devices.
- Risks/study notes: several optional platform devices are registered by compatible-string checks and `psci_smp_available()`, so behavior changes materially with firmware/DT.

## `sources/bpf-next/arch/arm/mach-ux500/Kconfig`
- Purpose: Kconfig root for ST-Ericsson U8500/Ux500 support.
- Important symbols/config: selects GIC, L2X0, PRCMU, ABX500 pinctrl/regulator pieces, SMP helpers, and reset controller; `UX500_DEBUG_UART` picks low-level debug UART.
- Dependencies/integration: `ARCH_MULTI_V7` only, with `UX500_SOC_DB8500` forced on.
- Risks/study notes: a large amount of platform support is delegated to external PRCMU/ABX500 subsystems.

## `sources/bpf-next/arch/arm/mach-ux500/Makefile`
- Purpose: build rules for Ux500 machine support.
- Important symbols/config: always links `pm.o`; conditionally links `cpu-db8500.o` and `platsmp.o`.
- Dependencies/integration: DB8500 is the only SoC covered in this subset.
- Risks/study notes: PM support is always present even without SMP.

## `sources/bpf-next/arch/arm/mach-ux500/cpu-db8500.c`
- Purpose: DB8500 DT machine support including IRQ/PM init, L2 unlock workaround, restart, and OF device population.
- Important symbols: `ux500_l2x0_unlock()` clears PL310 lockdown registers; `ux500_init_irq()` initializes irqchip, PRCMU, PM, and outer-cache secure-write hook; `ux500_restart()` calls `prcmu_system_reset(0)`; `u8500_init_machine()` populates from selected bus nodes.
- Dependencies/integration: depends on PRCMU, L2X0, outer-cache, DT resources, and registers `DT_MACHINE_START(U8500_DT, ...)`.
- Risks/study notes: `ux500_l2c310_write_sec()` is a no-op, documenting lack of secure-register access; PRCMU resource lookup failure disables PM setup.

## `sources/bpf-next/arch/arm/mach-ux500/platsmp.c`
- Purpose: Ux500 SMP bring-up using backup RAM mailboxes and SCU enablement.
- Important symbols: `UX500_CPU1_JUMPADDR_OFFSET` and `UX500_CPU1_WAKEMAGIC_OFFSET`; `ux500_smp_prepare_cpus()` maps backup RAM and SCU, enables SCU, and marks CPUs possible; `ux500_boot_secondary()` writes `secondary_startup` and a magic wake value, then sends an IPI.
- Dependencies/integration: exposed via `CPU_METHOD_OF_DECLARE(..., "ste,dbx500-smp", ...)`.
- Risks/study notes: implementation is tailored to ROM behavior waiting on backup RAM magic; only hotplug action shown is `wfi()` in `ux500_cpu_die()`.

## `sources/bpf-next/arch/arm/mach-ux500/pm.c`
- Purpose: Ux500 PRCMU/GIC coupling helpers and minimal suspend registration.
- Important symbols: `prcmu_gic_decouple()`, `prcmu_gic_recouple()`, `prcmu_gic_pending_irq()`, `prcmu_pending_irq()`, `prcmu_is_cpu_in_wfi()`, `prcmu_copy_gic_settings()`, and `ux500_pm_init()`.
- Dependencies/integration: depends on mapped PRCMU registers and GIC distributor base; `ux500_pm_init()` is called from IRQ init in `cpu-db8500.c`.
- Risks/study notes: comments explicitly note coupling semantics and pending-vs-enabled checks; suspend implementation is only `cpu_do_idle()`, so deeper states are elsewhere or absent.

## `sources/bpf-next/arch/arm/mach-versatile/Kconfig`
- Purpose: shared Kconfig for Versatile, Integrator, RealView, and Versatile Express ARM development platforms.
- Important symbols/config: large menu tree controlling board/core-tile combinations, timer/GIC/VIC selections, optional SMP/hotplug/TC2 PM support, and various CPU-type dependencies.
- Dependencies/integration: this file is the top-level compile-time switchboard for all later versatile/realview/vexpress objects.
- Risks/study notes: many options are mutually dependent on ARM architecture generation and specific core tiles; runtime code often assumes DT-only boot on newer platforms.

## `sources/bpf-next/arch/arm/mach-versatile/Makefile`
- Purpose: build wiring for all Versatile-family platforms and shared SMP/hotplug support.
- Important symbols/config: board objects for Versatile, Integrator AP/CP, RealView, VExpress, MPS2; shared SMP objects under `CONFIG_SMP`; special per-object flags for `spc.o` and `tc2_pm.o`.
- Dependencies/integration: VExpress uses `v2m.o` as base plus optional SPC/TC2 PM; RealView/VExpress have extra SMP variants.
- Risks/study notes: many boards share common SMP primitives, so runtime DT `enable-method` and machine match selection matter.

## `sources/bpf-next/arch/arm/mach-versatile/headsmp.S`
- Purpose: holding-pen secondary CPU entry for RealView/VExpress-style platforms.
- Important symbols: `versatile_secondary_startup` polls `versatile_cpu_release` until the logical ID matches, then jumps to generic `secondary_startup`.
- Dependencies/integration: works with `versatile_cpu_release` management in `platsmp.c`.
- Risks/study notes: this is explicitly a firmware/board workaround path, not a model for real per-CPU release hardware.

## `sources/bpf-next/arch/arm/mach-versatile/hotplug.c`
- Purpose: imitation hotplug support for development boards lacking real CPU power control.
- Important symbols: `versatile_immitation_enter_lowpower()`, `versatile_immitation_do_lowpower()`, `versatile_immitation_leave_lowpower()`, `versatile_immitation_cpu_die()`.
- Dependencies/integration: used by RealView/VExpress hotplug callbacks with different ACTLR masks.
- Risks/study notes: comments clearly warn this is fake hotplug; CPUs only spin in WFI and rely on release-variable checks, so it should not be copied to real hardware.

## `sources/bpf-next/arch/arm/mach-versatile/integrator-cm.h`
- Purpose: declarations and bit definitions for Integrator core-module control registers.
- Important symbols: `cm_get()`, `cm_control()`, `cm_init()`, `cm_clear_irqs()`, and many `CM_CTRL_*` bit macros for AP/CP modules.
- Dependencies/integration: shared by Integrator AP/CP machine files and common Integrator support.
- Risks/study notes: pure register-definition header; actual MMIO lifetime is handled in `integrator.c`.

## `sources/bpf-next/arch/arm/mach-versatile/integrator-hardware.h`
- Purpose: exhaustive Integrator platform memory map and register constant header.
- Important symbols: `IO_ADDRESS()` translation, boot ROM/SSRAM/SDRAM/logic-module bases, header/system/EBI register blocks, interrupt offsets, timer/UART/MMC/GPIO bases, and board-specific control bits.
- Dependencies/integration: central hardware contract for Integrator AP/CP support.
- Risks/study notes: very broad, legacy-style header with hard-coded physical layout; much of the rest of the Integrator code depends on these exact constants.

## `sources/bpf-next/arch/arm/mach-versatile/integrator.c`
- Purpose: common Integrator helpers for core-module register access and low-memory reservation.
- Important symbols: `cm_base`, `cm_get()`, `cm_control()`, `cm_clear_irqs()`, `cm_init()` mapping the core-module node, and `integrator_reserve()` reserving low memory up to `swapper_pg_dir`.
- Dependencies/integration: consumed by AP/CP machine files and relies on DT-compatible `"arm,core-module-integrator"`.
- Risks/study notes: `cm_init()` logs critical errors but does not panic; low-memory reservation is a workaround for DMA assumptions, not a generic allocator policy.

## `sources/bpf-next/arch/arm/mach-versatile/integrator.h`
- Purpose: small public header for Integrator machine glue.
- Important symbols: extern `ap_uart_data`; prototypes for `integrator_init_early()`, `integrator_init()`, and `integrator_reserve()`.
- Dependencies/integration: included by AP/CP code.
- Risks/study notes: declarations are broader than the visible implementations in this subset, so some referenced functions are elsewhere.

## `sources/bpf-next/arch/arm/mach-versatile/integrator_ap.c`
- Purpose: Integrator/AP DT machine support with static mappings, IRQ syscore save/restore, PL010 modem-control callback, and OF population auxdata.
- Important symbols: `ap_io_desc`, `irq_syscore_ops`, `integrator_uart_set_mctrl()`, `ap_uart_data`, `ap_auxdata_lookup`, and `DT_MACHINE_START(INTEGRATOR_AP_DT, ...)`.
- Dependencies/integration: relies on regmap access to AP syscon, common `cm_init()`, and DT population of PrimeCell UARTs with platform callbacks.
- Risks/study notes: modem-control writes split across CTRLS/CTRLC and only log errors; PM syscore path manually snapshots/restores IRQ enable state.

## `sources/bpf-next/arch/arm/mach-versatile/integrator_cp.c`
- Purpose: Integrator/CP DT machine support with static mappings, MMC status callback, sched_clock from CM counter, IRQ init, and OF population.
- Important symbols: `intcp_io_desc`, `mmc_status()`, `mmc_data`, `intcp_read_sched_clock()`, `intcp_init_early()`, `intcp_auxdata_lookup`, and `DT_MACHINE_START(INTEGRATOR_CP_DT, ...)`.
- Dependencies/integration: uses syscon regmap for core-module counter and maps CP syscon for MMC interrupt latch handling.
- Risks/study notes: MMC card-insertion handling explicitly works around a sticky interrupt condition; sched_clock silently skips registration if syscon lookup fails.

## `sources/bpf-next/arch/arm/mach-versatile/platsmp-realview.c`
- Purpose: RealView-specific SMP preparation layered on the shared Versatile holding-pen model.
- Important symbols: `realview_smp_prepare_cpus()` maps/enables SCU, marks CPUs possible, and writes `versatile_secondary_startup` into a syscon flags register; `realview_dt_smp_ops` optionally uses imitation hotplug.
- Dependencies/integration: registered via `CPU_METHOD_OF_DECLARE(..., "arm,realview-smp", ...)`; depends on both SCU and syscon DT nodes.
- Risks/study notes: comments mention a fallback `"arm,arm11mp-scu"` compatible for bad older DTs, showing DT compatibility baggage.

## `sources/bpf-next/arch/arm/mach-versatile/platsmp-vexpress.c`
- Purpose: Versatile Express SMP setup, including optional MCPM takeover for multi-cluster systems.
- Important symbols: `vexpress_smp_init_ops()` checks every CPU node for an available `cci-control-port` and switches to MCPM if all exist; `vexpress_smp_dt_prepare_cpus()` enables SCU and writes `versatile_secondary_startup` to system flags; `vexpress_smp_dt_ops` optionally uses imitation hotplug.
- Dependencies/integration: depends on `CONFIG_MCPM`, CCI DT phandles, `vexpress_flags_set()`, and shared versatile SMP helpers.
- Risks/study notes: one missing/unavailable CCI control port forces fallback to simpler SMP ops.

## `sources/bpf-next/arch/arm/mach-versatile/platsmp.c`
- Purpose: shared holding-pen SMP implementation for boards without per-CPU release hardware.
- Important symbols: global `volatile int versatile_cpu_release`; `versatile_write_cpu_release()` with cache sync; `versatile_secondary_init()` clears the release flag and synchronizes with `versatile_lock`; `versatile_boot_secondary()` writes the target MPIDR, sends wakeup IPI, and waits for release to reset.
- Dependencies/integration: paired with `headsmp.S` and used by RealView/VExpress SMP ops.
- Risks/study notes: explicitly development-board-specific; visibility of `versatile_cpu_release` outside coherency is critical, hence manual cache synchronization.

## `sources/bpf-next/arch/arm/mach-versatile/platsmp.h`
- Purpose: shared declarations for versatile-family SMP helpers.
- Important symbols: `versatile_cpu_release`, `versatile_secondary_startup()`, `versatile_secondary_init()`, `versatile_boot_secondary()`, and `versatile_immitation_cpu_die()`.
- Dependencies/integration: consumed by all versatile-family SMP variants.
- Risks/study notes: minimal glue header.

## `sources/bpf-next/arch/arm/mach-versatile/realview.c`
- Purpose: DT machine descriptor for RealView boards.
- Important symbols: `realview_dt_platform_compat[]`; `DT_MACHINE_START(REALVIEW_DT, ...)` with optional `dma_zone_size` and permissive L2C aux mask.
- Dependencies/integration: runtime init is delegated to generic drivers and SMP code, not here.
- Risks/study notes: extremely thin file; DT compatibility and shared support do almost all the work.

## `sources/bpf-next/arch/arm/mach-versatile/spc.c`
- Purpose: driver-like support for the Versatile Express Serial Power Controller, covering wake IRQ masks, resume addresses, cluster powerdown, DVFS/OPP discovery, and per-CPU clock registration.
- Important symbols: `struct ve_spc_drvdata`, `ve_spc_*` control helpers, IRQ-completion protocol around `PWC_STATUS`, OPP parsing via `ve_spc_populate_opps()`, and clock ops `spc_recalc_rate`/`spc_determine_rate`/`spc_set_rate`.
- Dependencies/integration: initialized by `tc2_pm.c`; later registers CPU clocks and OPP tables at `device_initcall`, then exposes a `vexpress-spc-cpufreq` platform device.
- Risks/study notes: global singleton `info` means one SPC instance only; timeout-based semaphore/completion protocol is central; cluster numbering depends on runtime `a15_clusid`.

## `sources/bpf-next/arch/arm/mach-versatile/spc.h`
- Purpose: exported SPC control API for TC2 power-management code.
- Important symbols: init, wakeup IRQ, resume-address, powerdown, and `ve_spc_cpu_in_wfi()` prototypes.
- Dependencies/integration: used directly by `tc2_pm.c`.
- Risks/study notes: no implementation detail here, only the control surface.

## `sources/bpf-next/arch/arm/mach-versatile/tc2_pm.c`
- Purpose: MCPM platform power-management implementation for Versatile Express TC2 big.LITTLE systems.
- Important symbols: SCC/SPC register offsets, `tc2_pm_power_ops`, helpers for CPU/cluster powerup/down and cache disable, `tc2_pm_wait_for_powerdown()`, and `tc2_pm_init()` which initializes SCC/SPC/CCI and registers with MCPM.
- Dependencies/integration: uses `ve_spc_*` APIs, CCI control, MCPM registration/sync init, and reads cluster topology from SCC registers.
- Risks/study notes: powerdown waits check both reset state and WFI because either may happen first; boot CPU bounds are validated early and failures abort power-management install.

## `sources/bpf-next/arch/arm/mach-versatile/v2m-mps2.c`
- Purpose: minimal DT machine descriptor for ARM MPS2.
- Important symbols: `mps2_compat[]` and `DT_MACHINE_START(MPS2DT, ...)`.
- Dependencies/integration: purely compatibility-based registration.
- Risks/study notes: no special init logic is present here.

## `sources/bpf-next/arch/arm/mach-versatile/v2m.c`
- Purpose: Versatile Express base machine descriptor plus helper to write the system flags register used for secondary CPU boot.
- Important symbols: `vexpress_flags_set()` lazily maps `"arm,vexpress-sysreg"` and writes `SYS_FLAGSCLR`/`SYS_FLAGSSET`; `DT_MACHINE_START(VEXPRESS_DT, ...)` installs VExpress SMP ops and optional `smp_init`.
- Dependencies/integration: `vexpress_flags_set()` is used by `platsmp-vexpress.c`.
- Risks/study notes: lazy static mapping has no unmap path, which is fine for machine init code; warns if sysreg mapping is unavailable.

## `sources/bpf-next/arch/arm/mach-versatile/versatile.c`
- Purpose: DT machine support for Versatile boards, including MMCI status callbacks, static system-controller mapping, timer-clock setup, PCI-backplane detection, and OF population.
- Important symbols: `mmc_status()`, `mmc0_plat_data`/`mmc1_plat_data`, `versatile_auxdata_lookup`, `versatile_map_io()`, `versatile_init_early()`, `versatile_dt_pci_init()`, and `DT_MACHINE_START(VERSATILE_PB, ...)`.
- Dependencies/integration: relies on system-controller MMIO, DT node mutation via `of_update_property()` to disable absent PCI, and generic OF population.
- Risks/study notes: PCI detection mutates the live device tree property set; system-controller mapping is assumed for both timer setup and MMC status.

## `sources/bpf-next/arch/arm/mach-versatile/vexpress.h`
- Purpose: small header exposing VExpress SMP helpers.
- Important symbols: `vexpress_smp_init_ops()`, `vexpress_flags_set()`, and extern `vexpress_smp_dt_ops`.
- Dependencies/integration: used by VExpress machine and SMP code.
- Risks/study notes: pure glue.

## `sources/bpf-next/arch/arm/mach-vt8500/Kconfig`
- Purpose: Kconfig entries for VIA/WonderMedia VT8500-family ARM SoCs.
- Important symbols/config: hidden `ARCH_VT8500` selects GPIO, timer, pinctrl; user-facing `ARCH_WM8505`, `ARCH_WM8750`, and `ARCH_WM8850` target ARMv5/v6/v7 families.
- Dependencies/integration: compile-time family selection only; runtime support is unified in `vt8500.c`.
- Risks/study notes: broad compatibility implies runtime code must handle legacy fallbacks.

## `sources/bpf-next/arch/arm/mach-vt8500/Makefile`
- Purpose: build rule for VT8500-family machine support.
- Important symbols/config: `vt8500.o` is linked when `CONFIG_ARCH_VT8500`.
- Dependencies/integration: single-object platform support.
- Risks/study notes: no per-SoC split in this subset.

## `sources/bpf-next/arch/arm/mach-vt8500/vt8500.c`
- Purpose: DT machine support for VIA/WonderMedia SoCs, with static MMIO mapping, restart, power-off, and legacy framebuffer GPIO-mux setup.
- Important symbols: `vt8500_map_io()`, `vt8500_restart()`, `vt8500_power_off()`, `vt8500_init()`, and `vt8500_dt_compat[]`; legacy fallback bases `LEGACY_GPIO_BASE` and `LEGACY_PMC_BASE`.
- Dependencies/integration: uses OF lookup where available but falls back to hard-coded `ioremap()` addresses; registers platform power-off handler when PMC mapping succeeds.
- Risks/study notes: framebuffer pinmux setup is conditional on framebuffer Kconfig and uses ad hoc register pokes; legacy fallbacks keep old DTs working but hard-code physical addresses.

## `sources/bpf-next/arch/arm/mach-zynq/Kconfig`
- Purpose: Kconfig root for Xilinx Zynq-7000 ARM Cortex-A9 support.
- Important symbols/config: selects GIC, global timer, TTC timer, AMBA, SCU/TWD for SMP, pinctrl, and SOC bus.
- Dependencies/integration: `ARCH_MULTI_V7` only.
- Risks/study notes: SMP and PM details live in the machine sources, not here.

## `sources/bpf-next/arch/arm/mach-zynq/Makefile`
- Purpose: build rules for Zynq machine support.
- Important symbols/config: always links `common.o`, `slcr.o`, `pm.o`; conditionally links `headsmp.o` and `platsmp.o`.
- Dependencies/integration: SLCR and PM are baseline even without SMP.
- Risks/study notes: assembly trampoline is only built for SMP.

## `sources/bpf-next/arch/arm/mach-zynq/common.c`
- Purpose: main Zynq DT machine file handling low-memory reservation, SoC revision discovery, SCU mapping, clock/timer/IRQ init, OF population, and late PM setup.
- Important symbols: `zynq_scu_base`; `zynq_memory_init()` reserves first 512 KiB for DMA constraints; `zynq_get_revision()` reads devcfg version; `zynq_init_machine()` registers a SOC device and populates DT; `zynq_timer_init()`, `zynq_map_io()`, `zynq_irq_init()`, and `DT_MACHINE_START`.
- Dependencies/integration: uses SLCR helpers, Zynq clock init, `soc_device_register()`, SCU mapping from `scu_a9_get_base()`, and Zynq SMP ops.
- Risks/study notes: revision and device ID are runtime-discovered from MMIO; failure to map SCU or devcfg leads to degraded or aborted platform setup.

## `sources/bpf-next/arch/arm/mach-zynq/common.h`
- Purpose: common declarations and inline PM helper for Zynq machine files.
- Important symbols: SLCR accessors, SMP trampoline symbols, `zynq_cpun_start()`, `zynq_smp_ops`, `zynq_scu_base`, `zynq_pm_late_init()`, and inline `zynq_core_pm_init()` that sets A9 clock-gating bits.
- Dependencies/integration: included by `common.c`, `platsmp.c`, `pm.c`, `slcr.c`.
- Risks/study notes: `zynq_core_pm_init()` is raw inline assembly, so callers must use it in the expected CPU context.

## `sources/bpf-next/arch/arm/mach-zynq/headsmp.S`
- Purpose: tiny secondary trampoline placed at address 0 for Zynq secondary CPU boot.
- Important symbols: `zynq_secondary_trampoline`, writable word `zynq_secondary_trampoline_jump`, and end marker `zynq_secondary_trampoline_end`.
- Dependencies/integration: `platsmp.c` copies this trampoline to physical 0 and patches the jump target.
- Risks/study notes: start address must be aligned and accessible at low memory; BE8 handling is explicit.

## `sources/bpf-next/arch/arm/mach-zynq/platsmp.c`
- Purpose: Zynq SMP bring-up and optional hotplug using an SLCR-controlled stop/start mechanism and a low-memory trampoline.
- Important symbols: `ncores`; `zynq_cpun_start()` stops a CPU, optionally writes trampoline code to address 0, flushes caches, then starts it via SLCR; `zynq_smp_init_cpus()`, `zynq_smp_prepare_cpus()`, `zynq_secondary_init()`, and optional `zynq_cpu_die()`/`zynq_cpu_kill()`.
- Dependencies/integration: depends on `zynq_scu_base`, SLCR helpers, the assembly trampoline, and generic ARM secondary entry `secondary_startup_arm`.
- Risks/study notes: address validation in `zynq_cpun_start()` is subtle; low-memory access differs depending on whether `PAGE_OFFSET` is physically 0; hotplug is effectively WFI-based because no true power control is shown.

## `sources/bpf-next/arch/arm/mach-zynq/pm.c`
- Purpose: late DDR controller PM tuning for Zynq.
- Important symbols: `ddrc_base`; `zynq_pm_ioremap()`; `zynq_pm_late_init()` sets `DDRC_CLOCKSTOP_MASK` in `DDRC_DRAM_PARAM_REG3_OFFS`.
- Dependencies/integration: called from `zynq_init_late()` after core PM init.
- Risks/study notes: if DDRC mapping fails, code only warns and leaves clock-stop support disabled.

## `sources/bpf-next/arch/arm/mach-zynq/slcr.c`
- Purpose: Zynq SLCR access layer, restart handler, CPU start/stop/state helpers, and early SLCR init/unlock.
- Important symbols: `zynq_slcr_base`, `zynq_slcr_regmap`, `zynq_slcr_get_device_id()`, `zynq_slcr_cpu_start()`, `zynq_slcr_cpu_stop()`, `zynq_slcr_cpu_state_read()/write()`, restart notifier `zynq_slcr_restart_nb`, and `zynq_early_slcr_init()`.
- Dependencies/integration: uses OF iomap plus syscon regmap lookup for `"xlnx,zynq-slcr"`, registers restart handler, and applies the documented `SLCR_L2C_RAM` advisory workaround.
- Risks/study notes: early init `BUG()`s if the SLCR node or mapping is missing; CPU liveness state is encoded into top bits of `SLCR_REBOOT_STATUS`, so other firmware/software touching that register could interfere.
