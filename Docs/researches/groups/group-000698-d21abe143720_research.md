## `sources/bpf-next/arch/arm/mach-exynos/exynos.c`
- Purpose: top-level Exynos DT machine descriptor; wires early IO mapping, IRQ init, machine init, PM init, DT compatibility, and memory-node fixup into `DT_MACHINE_START(EXYNOS_DT, ...)`.
- Important symbols: `exynos_sysram_init()`, `exynos_init_io()`, `exynos_init_irq()`, `exynos_dt_machine_init()`, `exynos_set_delayed_reset_assertion()`, globals `sysram_base_addr/sysram_ns_base_addr/sysram_base_phys`, CPU ID/revision accessors.
- Dependencies/integration/risk: depends on DT nodes for chipid, sysram, PMU and on helpers from `common.h`; cpuidle registration is gated by SoC/machine compatibility checks; early flat-DT chipid mapping and hard-coded compat lists are fragile if DT bindings or board strings diverge.

## `sources/bpf-next/arch/arm/mach-exynos/firmware.c`
- Purpose: secure-firmware integration layer for Exynos idle, suspend, secondary CPU boot, boot-vector programming, and secure L2/CP15 restore handling.
- Important symbols: `exynos_firmware_ops`, `exynos_do_idle()`, `exynos_suspend()/resume()`, `exynos_cpu_boot()`, `exynos_set/get_cpu_boot_addr()`, `exynos_secure_firmware_available()`, `exynos_l2_write_sec()`, `exynos_set_boot_flag()/clear_boot_flag()`.
- Dependencies/integration/risk: uses `exynos_smc()` command ABI from `smc.h`, sysram non-secure window, `register_firmware_ops()`, and outer-cache hooks; SoC-specific register offsets and special cases (`exynos4412`, `exynos3250`, `google,manta`) are correctness-critical and easy to regress.

## `sources/bpf-next/arch/arm/mach-exynos/headsmp.S`
- Purpose: secondary CPU holding-pen entry for Exynos4 SMP bring-up before jumping into generic `secondary_startup`.
- Important symbols: `exynos4_secondary_startup`, global `exynos_pen_release` lookup via position-independent literal pair at label `1`.
- Dependencies/integration/risk: tightly coupled to `platsmp.c` pen protocol and cache-coherency assumptions; busy-spin release loop has no timeout and depends on correct visibility of `exynos_pen_release`.

## `sources/bpf-next/arch/arm/mach-exynos/mcpm-exynos.c`
- Purpose: MCPM platform support for Exynos5420/5800 big.LITTLE systems, including CPU/cluster power sequencing, coherency teardown, and resume entry-point setup.
- Important symbols: `exynos_power_ops`, `exynos_cpu_powerup()/powerdown_prepare()`, `exynos_cluster_cache_disable()`, `exynos_mcpm_setup_entry_point()`, `exynos_mcpm_init()`, `exynos_v7_exit_coherency_flush` macro.
- Dependencies/integration/risk: depends on CCI, PMU MMIO, non-secure sysram, `mcpm_*` APIs, and secure firmware detection; erratum-sensitive inline assembly and cluster-number assumptions are high-risk low-level code.

## `sources/bpf-next/arch/arm/mach-exynos/platsmp.c`
- Purpose: SMP bring-up/hotplug support for non-MCPM Exynos systems using holding-pen release, PMU power control, SCU enablement, and boot-address programming.
- Important symbols: `exynos_pen_release`, `exynos_cpu_power_{down,up,state}()`, `exynos_cluster_power_{down,up,state}()`, `exynos_set/get_boot_addr()`, `exynos_boot_secondary()`, `exynos_smp_ops`.
- Dependencies/integration/risk: integrates with firmware ops when available and falls back to sysram/PMU boot registers; comment-marked “cargo culted” pen logic and mixed firmware/register boot paths deserve careful review during changes.

## `sources/bpf-next/arch/arm/mach-exynos/pm.c`
- Purpose: AFTR/cpuidle support for Exynos, including boot-vector setup, central-sequence handling, CPU register save/restore, and coupled-idle coordination for dual-core parts.
- Important symbols: `exynos_enter_aftr()`, `exynos_aftr_finisher()`, `exynos_cpu_save/restore_register()`, `cpuidle_coupled_exynos_data`, `exynos_cpu0_enter_aftr()`, `exynos_cpu1_powerdown()`.
- Dependencies/integration/risk: depends on PMU/sysram layout, firmware idle/resume ops, SCU, and SoC-specific wake logic; CPU0/CPU1 coordination uses polling and shared atomics, so ordering bugs can produce stuck idle or failed wakeups.

## `sources/bpf-next/arch/arm/mach-exynos/sleep.S`
- Purpose: low-level resume entry points for Exynos sleep paths, including secure-firmware-assisted non-secure resume and optional L2C-310 reinitialization.
- Important symbols: `exynos_cpu_resume`, `exynos_cpu_resume_ns`, exported data `cp15_save_power`/`cp15_save_diag`, literal magic word `0x2bedf00d`.
- Dependencies/integration/risk: relies on `cpu_resume`, `smc` ABI, saved `l2x0_saved_regs`, and Cortex-A9 CP15 restore semantics; assembly must match firmware expectations exactly, especially register clobbering and physical-address relocation.

## `sources/bpf-next/arch/arm/mach-exynos/smc.h`
- Purpose: shared SMC ABI definition for Exynos secure monitor calls.
- Important symbols: command IDs like `SMC_CMD_SLEEP`, `SMC_CMD_CPU1BOOT`, `SMC_CMD_C15RESUME`, `SMC_CMD_L2X0*`, register-encoding macros `SMC_REG_ID_SFR_W(addr)`, and op/power-state constants.
- Dependencies/integration/risk: consumed by C and assembly suspend/firmware paths; numeric ABI stability matters because monitor firmware is external and incompatible values would fail silently or catastrophically.

## `sources/bpf-next/arch/arm/mach-exynos/suspend.c`
- Purpose: full system suspend/resume implementation for Exynos, including PMU wake-IRQ domain, SoC-specific suspend hooks, and platform suspend ops registration.
- Important symbols: `struct exynos_pm_data`, `exynos_pmu_irq_init()`, `exynos_suspend_enter()`, `exynos_pm_prepare()/resume()`, SoC variants `exynos3250_pm_data`, `exynos5420_pm_data`, `exynos_pm_init()`.
- Dependencies/integration/risk: depends on PMU DT node marked as interrupt-controller, regulator suspend helpers, firmware suspend ops, MCPM for 5420, and secure SMC register writes; wake-mask programming and sysram state save/restore are high-risk resume correctness points.

## `sources/bpf-next/arch/arm/mach-footbridge/Kconfig`
- Purpose: Kconfig entry for FootBridge-based ARMv4 systems, primarily EBSA285 and NetWinder.
- Important symbols/config: `ARCH_FOOTBRIDGE`, `ARCH_EBSA285_HOST`, `ARCH_NETWINDER`, always-on internal `FOOTBRIDGE`; selects PCI/ISA/timer support pieces and constrains to little-endian MMU ATAGS builds.
- Dependencies/integration/risk: build-time gating is strict and legacy-oriented; platform support assumes old ARM multi-v4 arrangements and machine types, so DT-era expectations do not apply here.

## `sources/bpf-next/arch/arm/mach-footbridge/Makefile`
- Purpose: build map for FootBridge objects.
- Important symbols/config: always builds common/ISA/DMA support; conditionally includes `dc21285.o`, `ebsa285.o`, `netwinder-hw.o`, timer variants, and PCI helpers based on board configs and `CONFIG_PCI`.
- Dependencies/integration/risk: object composition shows architecture split between shared bridge logic and board-specific glue; missing config combinations would quietly drop required timer or PCI code.

## `sources/bpf-next/arch/arm/mach-footbridge/common.c`
- Purpose: shared FootBridge runtime for IRQ dispatch, early memory clock parsing, IO mapping, and reboot.
- Important symbols: `dc21285_get_irq()`, `dc21285_handle_irq()`, exported `mem_fclk_21285`, `footbridge_init_irq()`, `footbridge_map_io()`, `footbridge_restart()`.
- Dependencies/integration/risk: depends on raw CSR register macros from `dec21285.h`, ISA IRQ chaining, ATAG/early param parsing, and board machine-type checks; direct MMIO dereferences and watchdog-reset sequencing are hardware-specific and nonportable.

## `sources/bpf-next/arch/arm/mach-footbridge/common.h`
- Purpose: small shared header exposing FootBridge init/restart/timer helpers across board files.
- Important symbols: prototypes for `footbridge_map_io`, `footbridge_init_irq`, timer init routines, ISA IRQ init, restart, and sched clock setup.
- Dependencies/integration/risk: mostly declaration glue; keep prototypes aligned with per-board machine descriptors and timer selection.

## `sources/bpf-next/arch/arm/mach-footbridge/dc21285-timer.c`
- Purpose: DC21285 timer integration as both clocksource/clockevent and scheduler clock for EBSA285-style systems.
- Important symbols: `cksrc_dc21285`, `ckevt_dc21285`, `footbridge_timer_init()`, `footbridge_sched_clock()`, timer CSR usage for TIMER1/2/3.
- Dependencies/integration/risk: depends on `mem_fclk_21285` frequency calibration from boot tags/params; wrong clock rate skews system time and periodic interrupt behavior.

## `sources/bpf-next/arch/arm/mach-footbridge/dc21285.c`
- Purpose: PCI host bridge implementation for the DC21285 FootBridge, including config-space access, bus resources, DMA offseting, and PCI error IRQ handling.
- Important symbols: `dc21285_ops`, `dc21285_setup()`, `dc21285_preinit()/postinit()`, `dc21285_base_address()`, multiple PCI error IRQ handlers and timers.
- Dependencies/integration/risk: depends on CSR space, ARM PCI core `hw_pci`, notifier-based DMA offsets, and board PCI init files; config access uses inline assembly and abort-bit clearing, so subtle ordering or error handling bugs affect enumeration.

## `sources/bpf-next/arch/arm/mach-footbridge/dma-isa.c`
- Purpose: ISA DMA controller support layered on FootBridge IO space.
- Important symbols: port table `isa_dma_port`, `isa_enable_dma()/disable_dma()`, `isa_get_dma_residue()`, `isa_dma_ops`, `isa_dma_init()` as `core_initcall`.
- Dependencies/integration/risk: mixes legacy ISA programming, Linux DMA API mapping via fallback device, and autodetection by register echo; cache-coherency expectations for old ISA drivers and channel-width handling are key study points.

## `sources/bpf-next/arch/arm/mach-footbridge/ebsa285-pci.c`
- Purpose: EBSA285-specific PCI controller registration and IRQ routing.
- Important symbols: `ebsa285_map_irq()` with special-case CONTAQ 82C693 function routing, `ebsa285_pci`, `ebsa285_init_pci()`.
- Dependencies/integration/risk: integrates generic `dc21285_*` host logic with machine-type check; IRQ routing is table-driven and legacy-chip-specific.

## `sources/bpf-next/arch/arm/mach-footbridge/ebsa285.c`
- Purpose: EBSA285 machine descriptor plus optional LED class device registration.
- Important symbols: LED masks/state and callbacks under `CONFIG_NEW_LEDS`, `ebsa285_leds_init()`, `MACHINE_START(EBSA285, ...)`.
- Dependencies/integration/risk: LED logic maps XBus CS2 and uses inverse-on/off semantics; machine descriptor selects FootBridge timer path, so board behavior differs from NetWinder’s ISA timer choice.

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/hardware.h`
- Purpose: FootBridge/EBSA285 hardware address map and board GPIO/CPLD definitions.
- Important symbols: virtual base/size constants for XBus/CSR/PCI windows, `XBUS_SWITCH*` macros, PIC port addresses, NetWinder GPIO/CPLD bit definitions.
- Dependencies/integration/risk: foundational ABI for many source files; duplicated direct-access macros mean address changes or misuse would have broad impact.

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/irqs.h`
- Purpose: IRQ numbering and mask definitions for FootBridge and ISA interrupt sources.
- Important symbols: `_ISA_IRQ`, `_DC21285_IRQ`, named IRQs like `IRQ_TIMER1`, `IRQ_PCI`, mask bits `IRQ_MASK_*`, NetWinder aliases, `irq_canonicalize`.
- Dependencies/integration/risk: all IRQ chip code relies on this numbering; note mismatch between `NR_DC21285_IRQS` and named list extending to index 19, worth careful study when auditing IRQ ranges.

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/isa-dma.h`
- Purpose: minimal ISA DMA architecture constants.
- Important symbols: `MAX_DMA_CHANNELS`, `DMA_FLOPPY`, `DMA_ISA_CASCADE`.
- Dependencies/integration/risk: consumed by ISA DMA users; simple but part of the arch DMA ABI.

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/memory.h`
- Purpose: machine memory constants for FootBridge cache-flush area.
- Important symbols: `FLUSH_BASE`, `FLUSH_BASE_PHYS`.
- Dependencies/integration/risk: low-level MMU/cache code may depend on these fixed addresses; very small file but ABI-relevant.

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/uncompress.h`
- Purpose: decompressor-stage serial output for FootBridge/NetWinder kernels.
- Important symbols: `putc()`, `flush()`, `DC21285_BASE`, `SER0_BASE`, `arch_decomp_setup()`.
- Dependencies/integration/risk: runs before full kernel init with machine-type branching; raw polling IO can hang if boot environment or machine detection is wrong.

## `sources/bpf-next/arch/arm/mach-footbridge/isa-irq.c`
- Purpose: legacy ISA PIC initialization and chained interrupt handling behind a FootBridge host IRQ.
- Important symbols: low/high PIC `irq_chip`s, `isa_irq_handler()`, `isa_init_irq(host_irq)`, PIC resource claims.
- Dependencies/integration/risk: depends on 8259-compatible PIC presence detection via programmed test pattern; host IRQ wiring differs per board, and NetWinder has a special no-auto-enable quirk for ISA IRQ11.

## `sources/bpf-next/arch/arm/mach-footbridge/isa-rtc.c`
- Purpose: RTC probe/setup for ISA MC146818-style hardware.
- Important symbols: `isa_rtc_init()`, CMOS register programming for divider and 24-hour mode.
- Dependencies/integration/risk: only light initialization and battery warning; assumes direct ISA RTC presence and does not register devices itself.

## `sources/bpf-next/arch/arm/mach-footbridge/isa-timer.c`
- Purpose: ISA PIT timer hookup used on NetWinder.
- Important symbols: `isa_timer_init()`, `pit_timer_interrupt()`, `clocksource_i8253_init()`, `clockevent_i8253_init(false)`.
- Dependencies/integration/risk: straightforward wrapper over generic i8253 support; depends on ISA IRQ routing working first.

## `sources/bpf-next/arch/arm/mach-footbridge/isa.c`
- Purpose: registers ISA RTC and 8250 serial platform devices for FootBridge machines.
- Important symbols: `rtc_device`, `serial_device`, `serial_platform_data`, `footbridge_isa_init()`.
- Dependencies/integration/risk: assumes standard IO port locations/IRQs and calls `isa_rtc_init()` before device registration; serial resources are declared without explicit IRQ resources, relying on platform data.

## `sources/bpf-next/arch/arm/mach-footbridge/netwinder-hw.c`
- Purpose: NetWinder board hardware bring-up: SuperIO/GPIO/CPLD programming, sound/gameport init, restart path, and optional LEDs.
- Important symbols: Winbond helper family `wb977_*`, exported GPIO/CPLD APIs `nw_gpio_modify_*`, `nw_cpld_modify()`, `rwa010_*` audio init, `netwinder_restart()`, `MACHINE_START(NETWINDER, ...)`.
- Dependencies/integration/risk: extensive direct port programming with timing delays and magic sequences; extremely board-specific and fragile, especially the SuperIO/CPLD/audio init order and shared `nw_gpio_lock`.

## `sources/bpf-next/arch/arm/mach-footbridge/netwinder-pci.c`
- Purpose: NetWinder-specific PCI host registration and slot-based IRQ routing.
- Important symbols: `netwinder_map_irq()`, `netwinder_pci`, `netwinder_pci_init()`.
- Dependencies/integration/risk: routing is hard-coded by slot number, not vendor/device; unknown slots log errors and get IRQ 0.

## `sources/bpf-next/arch/arm/mach-gemini/Kconfig`
- Purpose: build-time enablement for Cortina Gemini SoCs.
- Important symbols/config: `ARCH_GEMINI`; selects reset-controller, AMBA, Gemini clocks/pinctrl, FTINTC010 timer/IRQ/GPIO support, and power-reset drivers.
- Dependencies/integration/risk: small but signals this mach directory is DT-centric and relies on several SoC-specific drivers outside the directory.

## `sources/bpf-next/arch/arm/mach-gemini/Makefile`
- Purpose: Gemini build map.
- Important symbols/config: only `board-dt.o` is built.
- Dependencies/integration/risk: indicates minimal machine layer with most functionality delegated to generic DT drivers.

## `sources/bpf-next/arch/arm/mach-gemini/board-dt.c`
- Purpose: DT machine descriptor for Gemini, plus an idle workaround and optional early UART mapping for debug.
- Important symbols: `gemini_idle()`, `gemini_init_machine()`, optional `gemini_map_io()`, `gemini_board_compat`.
- Dependencies/integration/risk: `gemini_idle()` explicitly enables IRQs around `cpu_do_idle()` due to broken hardware and calls out race risk in comments; this is the main notable behavior.

## `sources/bpf-next/arch/arm/mach-highbank/Kconfig`
- Purpose: build-time config for Calxeda Highbank/Midway systems.
- Important symbols/config: `ARCH_HIGHBANK`; selects PSCI, GIC, L2X0, SCU/TWD, PL320 mailbox, SP804 timer, and DMA zone for LPAE.
- Dependencies/integration/risk: signals architecture relies on firmware/PSCI and secure monitor integration rather than bespoke SMP code in this subset.

## `sources/bpf-next/arch/arm/mach-highbank/Makefile`
- Purpose: build map for Highbank.
- Important symbols/config: always builds `highbank.o`, `system.o`, `smc.o`; adds `pm.o` under `CONFIG_PM_SLEEP`.
- Dependencies/integration/risk: clear split between platform registration, reset path, secure monitor shim, and suspend support.

## `sources/bpf-next/arch/arm/mach-highbank/core.h`
- Purpose: shared Highbank declarations.
- Important symbols: `highbank_restart()`, `scu_base_addr`, conditional `highbank_pm_init()`, `highbank_smc1()`.
- Dependencies/integration/risk: thin glue header; `highbank_pm_init()` becomes no-op without suspend support.

## `sources/bpf-next/arch/arm/mach-highbank/highbank.c`
- Purpose: DT machine setup for Highbank/ECX-2000, including SCU mapping, secure L2 writes, IRQ init, platform poweroff, coherent-DMA notifiers, key notifications, and cpuidle device registration.
- Important symbols: `sregs_base`, `scu_base_addr`, `highbank_l2c310_write_sec()`, `highbank_platform_notifier()`, `highbank_init()`, `highbank_cpuidle_device`.
- Dependencies/integration/risk: depends on DT nodes (`hb-sregs`, `arm,cortex-a9`), PSCI suspend presence, PL320 IPC, and sysregs helpers; DMA coherence is enabled per-device by poking system registers based on compatible strings and MMIO base addresses.

## `sources/bpf-next/arch/arm/mach-highbank/pm.c`
- Purpose: Highbank suspend-to-RAM integration via PSCI CPU suspend.
- Important symbols: `HIGHBANK_SUSPEND_PARAM`, `highbank_suspend_finish()`, `highbank_pm_enter()`, `highbank_pm_ops`, `highbank_pm_init()`.
- Dependencies/integration/risk: relies entirely on `psci_ops.cpu_suspend`; cluster and CPU PM enter/exit pairing is important for correctness.

## `sources/bpf-next/arch/arm/mach-highbank/smc.S`
- Purpose: assembly shim for one-argument Highbank secure monitor calls.
- Important symbols: `highbank_smc1`, calling convention `fn` in `r0`, `arg` in `r1`, SMC number moved to `r12`.
- Dependencies/integration/risk: used by secure L2 controller writes; preserves many registers manually, so ABI mismatches would be hard to debug.

## `sources/bpf-next/arch/arm/mach-highbank/sysregs.h`
- Purpose: system-register offsets and inline power-request helpers for Highbank.
- Important symbols: `HB_SREG_A9_PWR_REQ`, `SREG_CPU_PWR_CTRL(c)`, `highbank_set_core_pwr()`, `highbank_set_pwr_{suspend,shutdown,soft_reset,hard_reset}()`, `highbank_clear_pwr_request()`.
- Dependencies/integration/risk: helpers branch between SCU power-mode writes and direct system-register writes depending on `scu_base_addr`; these are central to reset, poweroff, and suspend behavior.

## `sources/bpf-next/arch/arm/mach-highbank/system.c`
- Purpose: restart implementation for Highbank.
- Important symbols: `highbank_restart()`, using `highbank_set_pwr_hard_reset()` or `highbank_set_pwr_soft_reset()`.
- Dependencies/integration/risk: simple infinite-idle loop after writing power request; assumes firmware/hardware consumes the request.

## `sources/bpf-next/arch/arm/mach-hisi/Kconfig`
- Purpose: Kconfig menu for multiple HiSilicon ARM platform families.
- Important symbols/config: top-level `ARCH_HISI`; family options `ARCH_HI3xxx`, `ARCH_HIP01`, `ARCH_HIP04`, `ARCH_HIX5HD2`, `ARCH_SD5203` with selects for SCU/TWD/MCPM/GIC/global timer/etc.
- Dependencies/integration/risk: this directory mixes several unrelated SoC families with different SMP models; Kconfig selects expose whether generic or MCPM SMP paths are used.

## `sources/bpf-next/arch/arm/mach-hisi/Makefile`
- Purpose: build map for HiSilicon machine support.
- Important symbols/config: always `hisilicon.o`; adds `platmcpm.o` with `CONFIG_MCPM`, and `platsmp.o`/`hotplug.o` with `CONFIG_SMP`; `platmcpm.o` forces `-march=armv7-a`.
- Dependencies/integration/risk: build composition reflects split between HIP04 MCPM and other SMP-capable families.

## `sources/bpf-next/arch/arm/mach-hisi/core.h`
- Purpose: shared prototypes for HiSilicon CPU boot/hotplug helpers.
- Important symbols: `hi3xxx_set/get_cpu_jump`, `secondary_startup`, `hi3xxx_cpu_die/kill/set_cpu`, `hix5hd2_set_cpu`, `hip01_set_cpu`.
- Dependencies/integration/risk: declarations expose per-family CPU-power APIs used by SMP and hotplug code.

## `sources/bpf-next/arch/arm/mach-hisi/hisilicon.c`
- Purpose: minimal DT machine descriptor for Hi3620 family with early static sysctrl mapping.
- Important symbols: `hi3620_io_desc`, `hi3620_map_io()`, `hi3xxx_compat`.
- Dependencies/integration/risk: only maps sysctrl for early debug/io optimization; most runtime behavior lives elsewhere.

## `sources/bpf-next/arch/arm/mach-hisi/hotplug.c`
- Purpose: HiSilicon CPU power on/off and hotplug implementation across Hi3620, HIX5HD2, and HIP01.
- Important symbols: family-specific `*_set_cpu()` functions, `hi3xxx_hotplug_init()`, `cpu_enter_lowpower()`, `hi3xxx_cpu_die()/kill()`, `hix5hd2_cpu_die()`.
- Dependencies/integration/risk: relies on DT-mapped sysctrl blocks and exact register bit layouts; mixed-family reuse of a single `ctrl_base` and state variable is subtle and worth scrutiny.

## `sources/bpf-next/arch/arm/mach-hisi/platmcpm.c`
- Purpose: HIP04 MCPM-based SMP/hotplug support for quad-cluster Cortex-A15 systems, including reset sequencing and snoop-filter control.
- Important symbols: `hip04_cpu_table`, `hip04_set_snoop_filter()`, `hip04_boot_secondary()`, `hip04_cpu_die()/kill()`, `hip04_smp_init()`, `hip04_boot_method`.
- Dependencies/integration/risk: depends on DT bootwrapper metadata, memblock reservation, sysctrl/fabric mappings, and literal relocation contents for secondary startup; this is highly firmware-sensitive low-level code.

## `sources/bpf-next/arch/arm/mach-hisi/platsmp.c`
- Purpose: non-MCPM SMP support for Hi3xxx, HIX5HD2, and HIP01 families.
- Important symbols: `hi3xxx_set/get_cpu_jump()`, `hisi_enable_scu_a9()`, `hi3xxx_smp_prepare_cpus()`, `hi3xxx_boot_secondary()`, `hix5hd2_set_scu_boot_addr()`, `hip01_set_boot_addr()`, `CPU_METHOD_OF_DECLARE(...)`.
- Dependencies/integration/risk: combines several per-family boot protocols in one file; HIX5HD2/HiP01 write startup stubs into fixed physical memory, so wrong addresses or remap state would brick secondary bring-up.

## `sources/bpf-next/arch/arm/mach-imx/Kconfig`
- Purpose: Kconfig root for Freescale/NXP i.MX and related LS/Vybrid ARM platforms.
- Important symbols/config: `ARCH_MXC` and a large SoC matrix (`SOC_IMX*`, `SOC_VF610`, `SOC_LS1021A`) selecting IRQ controllers, power domains, SCU/TWD, GPC/SRC/ANATOP support, cpuidle, suspend, and AMP variants.
- Dependencies/integration/risk: configuration drives large conditional build combinations; many mach files assume specific selects like `HAVE_IMX_SRC` or `HAVE_IMX_GPC`.

## `sources/bpf-next/arch/arm/mach-imx/Makefile`
- Purpose: build map for the i.MX mach layer.
- Important symbols/config: always `cpu.o system.o irq-common.o`; conditionally builds SoC CPU/revision files, IRQ controller drivers, cpuidle, SMP/hotplug, suspend/resume, PM, and per-SoC machine descriptors.
- Dependencies/integration/risk: useful for understanding which helpers are shared versus SoC-specific; many objects are tied to `CONFIG_CPU_IDLE`, `CONFIG_SUSPEND`, and `CONFIG_ARM_CPU_SUSPEND`.

## `sources/bpf-next/arch/arm/mach-imx/anatop.c`
- Purpose: ANATOP analog block support for suspend preparation and SoC revision detection.
- Important symbols: `imx_anatop_pre_suspend()/post_resume()`, `imx_init_revision_from_anatop()`, `imx_anatop_init()`, voltage-control bit macros, `anatop` regmap.
- Dependencies/integration/risk: depends on ANATOP and SRC DT/syscon nodes plus DDR-type query from MMDC; revision decoding has SoC-specific register offsets and special handling for i.MX6ULZ detection.

## `sources/bpf-next/arch/arm/mach-imx/avic.c`
- Purpose: legacy AVIC interrupt-controller driver for older i.MX SoCs, with optional FIQ routing and suspend wake-mask support.
- Important symbols: `mxc_init_irq()`, `avic_handle_irq()`, `avic_init_gc()`, `domain`, optional `avic_set_irq_fiq()`, `IRQCHIP_DECLARE(imx_avic, ...)`.
- Dependencies/integration/risk: depends on direct AVIC MMIO, optional MX25 CCM low-power mask registers, generic irq chip/domain infrastructure, and `set_handle_irq`; it creates a legacy IRQ domain rather than hierarchical GIC-style mapping.

## `sources/bpf-next/arch/arm/mach-imx/common.h`
- Purpose: central declaration header for the i.MX mach layer.
- Important symbols: CPU/restart/revision APIs, AIPS/GPC/ANATOP/SRC helpers, cpuidle power-mode enums, suspend entry points, cpufreq/l2cache hooks, and exported `smp_operations`.
- Dependencies/integration/risk: core ABI across many files; reading this header is the fastest way to map subsystem boundaries in the directory.

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx25.c`
- Purpose: i.MX25 silicon revision detection from IIM.
- Important symbols: `mx25_read_cpu_rev()`, cached `mx25_cpu_rev`, exported `mx25_revision()`.
- Dependencies/integration/risk: depends on DT-compatible `fsl,imx25-iim`; simple rev mapping, but uses `BUG_ON(!iim_base)` so DT mapping failure is fatal.

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx27.c`
- Purpose: i.MX27 revision and part-number detection from CCM/sysctrl.
- Important symbols: `mx27_read_cpu_rev()`, `mx27_cpu_partnumber`, exported `mx27_revision()`.
- Dependencies/integration/risk: returns `-EINVAL` if part number is not expected `0x8821`; useful to note that revision probing also validates chip identity.

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx31.c`
- Purpose: i.MX31/I.MX31L silicon revision detection with printed naming.
- Important symbols: `mx31_cpu_type[]` lookup table, `mx31_read_cpu_rev()`, `mx31_revision()`.
- Dependencies/integration/risk: depends on IIM SREV codes and `imx_print_silicon_rev()`; table-based mapping is easy to audit but must track variant codes accurately.

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx35.c`
- Purpose: i.MX35 revision detection from IIM.
- Important symbols: `mx35_read_cpu_rev()`, cached `mx35_cpu_rev`, exported `mx35_revision()`.
- Dependencies/integration/risk: same pattern as other IIM-based revision files; fatal on missing DT mapping.

## `sources/bpf-next/arch/arm/mach-imx/cpu-imx5.c`
- Purpose: i.MX51/i.MX53 revision detection, i.MX51 NEON erratum workaround, and PMU debug enablement.
- Important symbols: `mx51_revision()`, `mx53_revision()`, `mx51_neon_fixup()`, `imx5_pmu_init()`, helper `imx5_read_srev_reg()`.
- Dependencies/integration/risk: shared cached `mx5_cpu_rev` implies callers must not mix MX51 and MX53 in one runtime context; NEON capability is patched by mutating `elf_hwcap`, and PMU init depends on secure-reg-access DT property.

## `sources/bpf-next/arch/arm/mach-imx/cpu.c`
- Purpose: shared CPU-type and SoC-revision state plus AIPS access-permission setup helpers.
- Important symbols: `__mxc_cpu_type`, `imx_soc_revision`, setters/getters, `imx_print_silicon_rev()`, `imx_set_aips()`, `imx_aips_allow_unprivileged_access()`.
- Dependencies/integration/risk: many machine files call into this early; AIPS writes alter trust/unprivileged access policy system-wide.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx5.c`
- Purpose: single-state cpuidle driver wrapper for i.MX5 using `arm_pm_idle()`.
- Important symbols: `imx5_cpuidle_driver`, `imx5_cpuidle_enter()`, `imx5_cpuidle_init()`.
- Dependencies/integration/risk: behavior is delegated almost entirely to whatever `arm_pm_idle` was installed by machine init.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6q.c`
- Purpose: cpuidle driver for i.MX6Q/DL with WFI and WAIT states plus FEC erratum gating.
- Important symbols: `imx6q_enter_wait()`, `num_idle_cpus`, `cpuidle_lock`, exported `imx6q_cpuidle_fec_irqs_used()/unused()`, `imx6q_cpuidle_init()`.
- Dependencies/integration/risk: WAIT is enabled only when all online CPUs are idle and reverts on exit; shared counter/locking must stay balanced, and FEC wakeup erratum handling disables the deep state dynamically.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6sl.c`
- Purpose: cpuidle driver for i.MX6SL WAIT mode with a documented clock workaround.
- Important symbols: `imx6sl_enter_wait()`, `imx6sl_cpuidle_driver`, `imx6sl_cpuidle_init()`.
- Dependencies/integration/risk: depends on `imx6sl_set_wait_clk()` workaround not shown here; sequence around `imx6_set_lpm()` is simple but hardware-specific.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx6sx.c`
- Purpose: cpuidle driver for i.MX6SX/i.MX6UL-class low-power idle, including optional ARM power-off state using `cpu_suspend`.
- Important symbols: `imx6sx_idle_finish()`, `imx6sx_enter_wait()`, three-state `imx6sx_cpuidle_driver`, `imx6sx_cpuidle_init()`.
- Dependencies/integration/risk: integrates GPC, RBC, CPU jump address, cluster PM entry, and cache flush; deeper idle is much closer to suspend and therefore high-risk if resume state setup changes.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle-imx7ulp.c`
- Purpose: cpuidle driver for i.MX7ULP WAIT/STOP states.
- Important symbols: `imx7ulp_enter_wait()`, `imx7ulp_cpuidle_driver`, `imx7ulp_cpuidle_init()`.
- Dependencies/integration/risk: just toggles low-power mode around `cpu_do_idle()`; correctness depends on `imx7ulp_set_lpm()` implementation outside this subset.

## `sources/bpf-next/arch/arm/mach-imx/cpuidle.h`
- Purpose: cpuidle init declarations with no-op stubs when `CONFIG_CPU_IDLE` is disabled.
- Important symbols: `imx5_cpuidle_init`, `imx6q_cpuidle_init`, `imx6sl_cpuidle_init`, `imx6sx_cpuidle_init`, `imx7ulp_cpuidle_init`.
- Dependencies/integration/risk: lightweight header, but it standardizes late-init call sites across machine files.

## `sources/bpf-next/arch/arm/mach-imx/crmregs-imx3.h`
- Purpose: dense register/bitfield header for i.MX3 CCM/CRM blocks.
- Important symbols: many `MXC_CCM_*` offsets and bit masks, exported `mx3_ccm_base`, clock constants `CKIH_CLK_FREQ`, `CKIL_CLK_FREQ`.
- Dependencies/integration/risk: used by `mm-imx3.c` and likely PM/clock code elsewhere; it is effectively register ABI documentation and worth consulting before changing any i.MX3 low-power path.

## `sources/bpf-next/arch/arm/mach-imx/gpc.c`
- Purpose: i.MX6 GPC interrupt-controller/power-controller glue, especially wake IRQ masking and low-power ARM/L2 control.
- Important symbols: `imx_gpc_set_arm_power_*`, `imx_gpc_pre_suspend()/post_resume()`, `imx_gpc_mask_all()/restore_all()`, `imx_gpc_irq_set_wake()`, hierarchical domain init `IRQCHIP_DECLARE(imx_gpc, ...)`, `imx_gpc_check_dt()`.
- Dependencies/integration/risk: sits between child IRQ users and parent GIC; wake-mask arrays and IMR save/restore are central to suspend correctness, and outdated DT handling intentionally degrades functionality.

## `sources/bpf-next/arch/arm/mach-imx/hardware.h`
- Purpose: foundational i.MX address-mapping and platform include header.
- Important symbols: `IMX_IO_P2V`, `IMX_IO_ADDRESS`, `addr_in_module`, `imx_map_entry`, inclusion of SoC-specific address headers.
- Dependencies/integration/risk: address translation macro is deliberately complex but shared by C and assembly; mistakes here would globally break static IO mappings.

## `sources/bpf-next/arch/arm/mach-imx/headsmp.S`
- Purpose: ARMv7 secondary startup shim for i.MX SMP systems, including diagnostic-register restore for non-A7 cores.
- Important symbols: `v7_secondary_startup`, `set_diag_reg` macro, literal `g_diag_reg` offset.
- Dependencies/integration/risk: skips diagnostic restore on Cortex-A7 by MIDR check; assembly assumes `g_diag_reg` is populated elsewhere before secondary boot.

## `sources/bpf-next/arch/arm/mach-imx/hotplug.c`
- Purpose: generic i.MX SMP hotplug shutdown/kill path.
- Important symbols: `imx_cpu_die()`, `imx_cpu_kill()`, use of `imx_set_cpu_arg()` as synchronization flag, `imx_enable_cpu()`, optional `imx_gpcv2_set_core1_pdn_pup_by_software(true)`.
- Dependencies/integration/risk: relies on CPU-argument scratch register semantics defined outside this subset; kill loop waits on side effects from dying CPU, so ordering matters.

## `sources/bpf-next/arch/arm/mach-imx/iim.h`
- Purpose: register/bitfield header for the IIM fuse block used in revision probing and fuse access.
- Important symbols: `MXC_IIMSREV`, many fuse and status register offsets, `MXC_IIMHWV*` bit definitions.
- Dependencies/integration/risk: mostly documentation/ABI for low-level IIM users.

## `sources/bpf-next/arch/arm/mach-imx/irq-common.c`
- Purpose: shared helper to route a Linux IRQ to FIQ-capable controller-specific backends.
- Important symbols: `mxc_set_irq_fiq()`, `struct mxc_extra_irq` usage via generic-chip `private`.
- Dependencies/integration/risk: only works for controllers that populate `gc->private`; returns `-ENOSYS` otherwise, so callers must tolerate unsupported paths.

## `sources/bpf-next/arch/arm/mach-imx/irq-common.h`
- Purpose: common IRQ helper definitions for i.MX.
- Important symbols: `FIQ_START`, `struct mxc_extra_irq`.
- Dependencies/integration/risk: small contract used by AVIC/TZIC-style controllers.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx1.c`
- Purpose: DT machine descriptor for i.MX1.
- Important symbols: `imx1_init_early()` sets `MXC_CPU_MX1`, `imx1_dt_board_compat`, machine restart via `mxc_restart`.
- Dependencies/integration/risk: minimal platform file; most behavior is delegated elsewhere.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx25.c`
- Purpose: DT machine descriptor for i.MX25 with AIPS permission setup and late PM init.
- Important symbols: `imx25_init_early()`, `imx25_dt_init()`, `imx25_pm_init`, compat list.
- Dependencies/integration/risk: `imx_aips_allow_unprivileged_access("fsl,imx25-aips")` is the notable machine-specific side effect.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx27.c`
- Purpose: DT machine descriptor and static IO mapping for i.MX27.
- Important symbols: `imx27_io_desc`, `mx27_map_io()`, `imx27_init_early()`, `imx27_pm_init`.
- Dependencies/integration/risk: uses static mapping rather than late `ioremap`; map coverage comments are useful study notes for legacy peripheral layout.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx31.c`
- Purpose: DT machine descriptor for i.MX31.
- Important symbols: `mx31_map_io`, `imx31_init_early`, compat list.
- Dependencies/integration/risk: minimal wrapper around shared i.MX3 init code.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx35.c`
- Purpose: DT machine descriptor for i.MX35.
- Important symbols: `mx35_map_io`, `imx35_init_early`, L2C aux defaults, compat list.
- Dependencies/integration/risk: again mostly a thin registration file.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx50.c`
- Purpose: DT machine descriptor for i.MX50.
- Important symbols: `imx50_init_early()` sets CPU type, compat list.
- Dependencies/integration/risk: very small; i.MX50-specific runtime setup is elsewhere.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx51.c`
- Purpose: DT machine descriptor for i.MX51 with hidden MIPI HSC programming, M4IF QoS setup, SRC init, PMU debug enable, NEON fixup, and PM init.
- Important symbols: `imx51_ipu_mipi_setup()`, `imx51_m4if_setup()`, `imx51_dt_init()`, `imx51_init_late()`.
- Dependencies/integration/risk: notable because it programs undocumented/under-documented hardware blocks directly; the MIPI legacy-mode setup is called out as BSP-derived.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx53.c`
- Purpose: DT machine descriptor for i.MX53 with SRC init, PMU debug enable, AIPS access setup, and PM init.
- Important symbols: `imx53_init_early()`, `imx53_dt_init()`, `imx53_init_late()`.
- Dependencies/integration/risk: simple integration file; late PM init is the main reason it exists.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6q.c`
- Purpose: main DT machine descriptor for i.MX6Q/DL/QP with IRQ init, ENET PHY/PTP setup, AXI QoS tweaks, cpuidle/cpufreq late init, and revision printing.
- Important symbols: `ksz9021rn_phy_fixup()`, `ventana_pciesw_early_fixup()`, `imx6q_1588_init()`, `imx6q_axi_init()`, `imx6q_init_irq()/machine()/late()`, `imx6q_dt_compat`.
- Dependencies/integration/risk: combines many board/SoC quirks; watch the i.MX6QP-vs-i.MX6Q revision reinterpretation and the early PCI bridge GPIO reset fixup.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6sl.c`
- Purpose: DT machine descriptor for i.MX6SL/i.MX6SLL with FEC clock mux setup and cpuidle/cpufreq late init.
- Important symbols: `imx6sl_fec_init()`, `imx6sl_init_irq()/machine()/late()`, compat list selecting SL vs SLL behavior.
- Dependencies/integration/risk: file multiplexes two related SoCs; late init chooses `imx6sl_cpuidle_init()` for SL and `imx6sx_cpuidle_init()` for SLL.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6sx.c`
- Purpose: DT machine descriptor for i.MX6SX.
- Important symbols: `imx6sx_init_irq()/machine()/late()`, `imx6sx_cpuidle_init()`, cpufreq platform device registration.
- Dependencies/integration/risk: thin wrapper, but selects the i.MX6SX-specific PM and cpuidle path.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx6ul.c`
- Purpose: DT machine descriptor for i.MX6UL/ULL/ULZ with revision printing, PM init, and reused cpuidle/cpufreq hooks.
- Important symbols: `imx6ul_init_irq()/machine()/late()`, compat list for UL/ULL/ULZ.
- Dependencies/integration/risk: uses `imx6sx_cpuidle_init()` despite different SoC naming, which is worth remembering when tracing idle behavior.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx7d-cm4.c`
- Purpose: DT machine descriptor for the Cortex-M4 half of i.MX7D AMP.
- Important symbols: compat `fsl,imx7d-cm4`, restart via `armv7m_restart`.
- Dependencies/integration/risk: very small and entirely ARMv7-M oriented.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx7d.c`
- Purpose: DT machine descriptor for i.MX7D/i.MX7S Cortex-A7 side, with ENET PHY clocking/setup and optional cpufreq-dt registration.
- Important symbols: `bcm54220_phy_fixup()`, `imx7d_enet_clk_sel()`, `imx7d_init_irq()/machine()/late()`, `imx7d_dt_compat`, SMP via `imx7_smp_ops`.
- Dependencies/integration/risk: much slimmer than i.MX6; notable because it sets no `of_platform_default_populate()` here, so device population may be handled elsewhere in this platform stack.

## `sources/bpf-next/arch/arm/mach-imx/mach-imx7ulp.c`
- Purpose: DT machine descriptor for i.MX7ULP with SIM-based revision decoding, PM init, cpufreq-dt, and cpuidle setup.
- Important symbols: `imx7ulp_set_revision()`, `imx7ulp_init_machine()`, `imx7ulp_init_late()`.
- Dependencies/integration/risk: revision mapping starts at B0 and backfills unknown values to `1.0`; uses syscon regmap rather than ANATOP for revision.

## `sources/bpf-next/arch/arm/mach-imx/mach-imxrt.c`
- Purpose: DT machine descriptor for ARMv7-M i.MXRT.
- Important symbols: compat `fsl,imxrt1050`, restart via `armv7m_restart`.
- Dependencies/integration/risk: very small; no Linux-A-class low-level setup here.

## `sources/bpf-next/arch/arm/mach-imx/mach-ls1021a.c`
- Purpose: DT machine descriptor for LS1021A in the i.MX/Freescale mach tree.
- Important symbols: compat list and SMP hookup `ls1021a_smp_ops`.
- Dependencies/integration/risk: minimal integration file; indicates this mach tree covers some non-i.MX Freescale parts too.

## `sources/bpf-next/arch/arm/mach-imx/mach-vf610.c`
- Purpose: DT machine descriptor for Vybrid VF5xx/VF6xx with CPU-type detection from MSCM.
- Important symbols: `vf610_detect_cpu()`, `vf610_init_machine()`, compat list for VF500/VF510/VF600/VF610/VF610M4.
- Dependencies/integration/risk: CPU type is inferred from MSCM `CPxCOUNT/CPxCFG1`; this determines later feature gating.

## `sources/bpf-next/arch/arm/mach-imx/mm-imx3.c`
- Purpose: shared i.MX31/i.MX35 low-level mapping and idle behavior, including custom ioremap attributes and CCM-based WAIT mode entry.
- Important symbols: `mx3_ccm_base`, `imx3_idle()`, `imx3_ioremap_caller()`, `mx31_map_io()/imx31_init_early()`, `mx35_map_io()/imx35_init_early()`.
- Dependencies/integration/risk: changes device mappings from `MT_DEVICE` to `MT_DEVICE_NONSHARED` for most low peripherals, except L2CC; that memory-attribute policy is subtle and performance/correctness sensitive.
