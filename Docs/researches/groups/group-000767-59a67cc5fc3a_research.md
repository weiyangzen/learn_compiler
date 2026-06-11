## `sources/bpf-next/arch/mips/alchemy/common/irq.c`
Purpose: Alchemy SoC interrupt-controller support for Au1000/Au1x00 families and Au1300 GPIC, including init, irq_chip ops, chained dispatch, and suspend/resume state save.

Important symbols/configuration: `struct alchemy_irqmap` drives per-SoC default IRQ type/priority tables; `au1x_ic{0,1}_*` implement IC0/IC1 mask/ack/unmask; `au1x_ic_settype()` programs `IC_CFG{0,1,2}` and binds `handle_edge_irq`/`handle_level_irq`; Au1300 uses `au1300_gpic_*`, `au1300_pinfunc_to_{gpio,dev}()`, `au1300_set_irq_priority()`, and `alchemy_gpic_init_irq()`.

Dependencies: heavy reliance on Alchemy MMIO register macros from `au1000.h`/`gpio-au1300.h`, generic Linux IRQ core (`irq_chip`, chained handlers, `generic_handle_irq`), MIPS CPU IRQ init, and syscore PM hooks.

Integration role: `arch_init_irq()` selects the correct controller implementation by `alchemy_get_cputype()`, wires controller request lines onto `MIPS_CPU_IRQ_BASE + 2..5`, and `plat_irq_dispatch()` routes raw CP0 pending bits into Linux IRQ numbers.

Risks: many handlers assume exact IRQ-base arithmetic and 32-source banks; `__ffs()` dispatch handles only the highest-priority pending bit per request read; `au1x_ic*_ack()` clears both edges and explicitly notes simultaneous-edge ambiguity; wake support on IC1 is limited to GPIO 0-7.

Study notes: compare legacy IC0/IC1 path vs Au1300 GPIC path; pay attention to PM save arrays (`alchemy_gpic_pmdata`) and to the distinction between internal Au1300 sources and multifunction GPIO-routed sources.

## `sources/bpf-next/arch/mips/alchemy/common/platform.c`
Purpose: registers core on-SoC platform devices for Alchemy CPUs: UARTs, USB host controllers, and Ethernet MACs.

Important symbols/configuration: `PORT()` macro builds `plat_serial8250_port` entries; `au1x00_uart_data` is indexed by CPU type; `alchemy_setup_uarts()` allocates per-CPU port tables and fills `uartclk`; `alchemy_setup_usb()` instantiates `ohci-platform`/`ehci-platform`; MAC resources come from `MAC_RES()` tables and `au1xxx_override_eth_cfg()` lets board code override ETH platdata.

Dependencies: Linux platform bus, clock framework, 8250 serial core, EHCI/OHCI platform pdata, PROM helper `prom_get_ethernet_addr()`, Alchemy USB power shim `alchemy_usb_control()`, and machine helpers like `alchemy_get_uarts()`/`alchemy_get_macs()`.

Integration role: `au1xxx_platform_init()` is `arch_initcall`, so common SoC devices appear before later board-specific device setup; board code can still override Ethernet config before registration.

Risks: `au1xx0_uart_device` and ETH platform devices are static singletons whose `platform_data`/`resource` pointers are mutated at init time; cleanup on partial failure is minimal; MAC1 enablement depends on `SYS_PF_NI2` pinmux state.

Study notes: this is shared SoC-level registration, not devboard-specific glue; read it together with `common/usb.c` and devboard files that add extra external peripherals.

## `sources/bpf-next/arch/mips/alchemy/common/power.c`
Purpose: top-level Alchemy sleep entry helper that snapshots/restores core system registers around CPU-family-specific suspend assembly.

Important symbols/configuration: `save_core_regs()` captures clock/PLL, pinmux, and static memory-controller state; `restore_core_regs()` restores them, skipping `CPUPLL` if `au1xxx_cpu_has_pll_wo()` says the PLL register is write-only; `au_sleep()` chooses `alchemy_sleep_au1000()`, `alchemy_sleep_au1550()`, or `alchemy_sleep_au1300()` by CPU type.

Dependencies: Alchemy system/static-memory register accessors (`alchemy_rdsys`, `alchemy_rdsmem`, `alchemy_wrsys`, `alchemy_wrsmem`) and the assembly entry points from `sleeper.S`.

Integration role: used by higher-level suspend logic, notably devboard PM code, as the architecture-specific “actually enter low-power state” call.

Risks: only “core” registers are preserved here; peripherals are expected to participate via their own PM paths; no default case in the CPU-type switch means unknown CPUs silently skip sleep backend selection.

Study notes: the restore ordering matters: PLL/clock domains first, then pinmux/static memory. Read with `sleeper.S` to understand what state is saved in C vs assembly.

## `sources/bpf-next/arch/mips/alchemy/common/prom.c`
Purpose: minimal PROM/bootloader interface for Alchemy boards, covering argv/env parsing, command line assembly, RAM sizing, and optional Ethernet MAC extraction.

Important symbols/configuration: globals `prom_argc`, `prom_argv`, `prom_envp`; `prom_init_cmdline()` concatenates argv into `arcs_cmdline`; `prom_getenv()` supports both YAMON `name`,`value` pairs and U-Boot `name=value`; `prom_init()` defaults memory to `64MB` if `memsize` env parsing fails; `prom_get_ethernet_addr()` parses `ethaddr` from env or cmdline.

Dependencies: MIPS firmware argument globals `fw_arg0..2`, memblock allocator, and shared kernel command-line buffer `arcs_cmdline`.

Integration role: early boot firmware handoff; later platform code uses `prom_get_ethernet_addr()` to seed network-device MAC addresses.

Risks: memory sizing trusts bootloader-supplied `memsize`; MAC parsing is permissive and does not validate format beyond nibble conversion; `str2hexnum()` returns `0` on invalid characters.

Study notes: useful because some later board code depends on bootloader environment rather than device tree or NVMEM.

## `sources/bpf-next/arch/mips/alchemy/common/setup.c`
Purpose: generic Alchemy platform memory/setup path, including DMA-coherency policy and optional big-physical-address fixups for PCI windows.

Important symbols/configuration: `alchemy_dma_coherent()` encodes per-CPU DMA coherency quirks, notably early Au1200 rev 0 USB incompatibility; `plat_mem_setup()` sets loops-per-jiffy, toggles `Config[OD]` erratum workaround, calls `board_setup()`, and publishes IO/MEM resource ranges; `fixup_bigphys_addr()` remaps 32-bit PCI memory-window addresses into the 36-bit physical region when enabled.

Dependencies: MIPS CP0 config helpers, board-specific `board_setup()`, global `dma_default_coherent`, and Alchemy constants from `au1000.h`.

Integration role: shared architecture bring-up before board and device registration; the `CONFIG_MIPS_FIXUP_BIGPHYS_ADDR` helpers support mapping PCI memory correctly on affected systems.

Risks: coherency policy is CPU/revision-based and global; wrong CPU identification would change DMA behavior; `fixup_bigphys_addr()` assumes a specific PCI mem window range and only handles addresses below 4GB.

Study notes: this file is the central non-DT Alchemy “machine setup” entry and connects architecture quirks to later platform-device registration.

## `sources/bpf-next/arch/mips/alchemy/common/sleeper.S`
Purpose: assembly suspend/resume stubs that put Au1xxx memory controllers and CPU into sleep and restore minimal execution context on wake.

Important symbols/configuration: `SETUP_SLEEP` saves GPRs and selected CP0 registers, flushes cache via `__flush_cache_all`, and programs boot ROM scratch regs with SP and wake return address; `DO_SLEEP` writes system sleep/power registers; `alchemy_sleep_au1000`, `alchemy_sleep_au1550`, `alchemy_sleep_au1300` contain SoC-family-specific SDRAM self-refresh/clock-disable sequences; `alchemy_sleep_wakeup` restores CP0/GPR state and calls `au1x00_fixup_config_od`.

Dependencies: low-level MIPS register definitions, boot ROM scratch register conventions, and C-side callers in `power.c`.

Integration role: final low-power transition code after C-side PM has saved higher-level configuration; wake returns directly into kernel context through `alchemy_sleep_wakeup`.

Risks: highly hardware-specific magic offsets and sequences; correctness depends on instructions being cached before memory sleep; only a subset of CPU state is preserved here, assuming standard kernel suspend context around it.

Study notes: the three sleep backends mostly differ in SDRAM controller programming. The scratch-register handoff is the key wakeup mechanism.

## `sources/bpf-next/arch/mips/alchemy/common/time.c`
Purpose: installs a 32.768 kHz counter-based clocksource/clockevent on Alchemy when firmware has enabled the RTC-style counters.

Important symbols/configuration: `au1x_counter1_clocksource` reads `AU1000_SYS_RTCREAD`; `au1x_rtcmatch2_clockdev` is a oneshot clockevent using `AU1000_SYS_RTCMATCH2`; `alchemy_time_init()` verifies `SYS_CNTRL_E0 | SYS_CNTRL_32S`, resets trim/counter state, registers the clocksource/event, and requests the `RTC_MATCH2` IRQ chosen from `alchemy_m2inttab`.

Dependencies: Linux clocksource/clockevents, Alchemy syscounter registers, and per-CPU `RTC_MATCH2` IRQ numbers.

Integration role: `plat_time_init()` selects the IRQ for the active CPU and disables `cpu_wait` fallback if the counter path is unavailable, because wait mode is incompatible with the generic r4k timer fallback.

Risks: hardware-detection comments already note `32S` can be sticky; the code uses bounded spin loops and silently falls back if timeouts expire; IRQ request failure only logs an error after clockevent registration.

Study notes: this file explains why low-power idle support depends on the 32 kHz counters. Read alongside PM code for wait/sleep interactions.

## `sources/bpf-next/arch/mips/alchemy/common/usb.c`
Purpose: shared USB block power/access management for multiple Alchemy CPU families, plus USB-related syscore suspend/resume.

Important symbols/configuration: per-family control paths `au1000_usb_control`, `au1200_usb_control`, `au1300_usb_control`; `alchemy_usb_control()` is the exported runtime API guarded by `alchemy_usb_lock`; family init functions program controller/PHY access defaults; PM helpers save minimal routing/config state in `alchemy_usb_pmdata` and restore it via syscore ops.

Dependencies: clock framework (`usbh_clk` on older chips), family-specific MMIO register definitions, and platform USB drivers that call `alchemy_usb_control()` through pdata callbacks.

Integration role: common USB abstraction used by `common/platform.c` EHCI/OHCI device registration and by suspend/resume sequencing.

Risks: strong hardware assumptions encoded as magic delays and undocumented bits (`USBCFG_UNKNOWN`, coherent-access bits, `USB_DWC_CTRL4` left untouched); suspend state saving is intentionally incomplete for some blocks and relies on drivers/firmware for the rest; older OHCI path polls reset-done forever.

Study notes: split the file mentally into Au1000/Au1550 OHCI-only path, Au1200 unified `USBCFG` path, and Au1300 DWC/PHY path.

## `sources/bpf-next/arch/mips/alchemy/common/vss.c`
Purpose: temporary Au1300 media-block power-gating control for VSS-managed blocks.

Important symbols/configuration: `VSS_GATE`, `VSS_CLKRST`, `VSS_FTR` register layout; `__enable_block()` and `__disable_block()` implement databook-prescribed sequencing; exported `au1300_vss_block_control()` serializes access with `au1300_vss_lock` and no-ops unless running on Au1300.

Dependencies: only Alchemy MMIO/CPU-type helpers and generic spinlocks.

Integration role: board or driver code can use it until a proper clock-framework integration exists, as the file header states.

Risks: stop-gap nature is explicit; interface takes raw `block` IDs with no validation; sequencing is magic-value heavy and untested outside Au1300.

Study notes: treat this as a hardware bring-up shim rather than a mature subsystem API.

## `sources/bpf-next/arch/mips/alchemy/devboards/Makefile`
Purpose: build manifest for Alchemy devboard support objects.

Important symbols/configuration: always builds `bcsr.o platform.o db1000.o db1200.o db1300.o db1550.o db1xxx.o`; conditionally adds `pm.o` under `CONFIG_PM`.

Dependencies: Kbuild object aggregation only.

Integration role: defines which board-support units participate in the Alchemy devboard machine build.

Risks: none beyond standard object-selection visibility.

Study notes: `pm.o` is optional and all other board support is unconditional for this machine family.

## `sources/bpf-next/arch/mips/alchemy/devboards/bcsr.c`
Purpose: abstraction over devboard CPLD/BCSR registers plus a cascaded IRQ controller for CPLD-generated interrupts.

Important symbols/configuration: `bcsr_init()` maps register slots across two physical ranges; exported `bcsr_read()`, `bcsr_write()`, `bcsr_mod()` serialize per-register access; `bcsr_init_irq()` programs CPLD interrupt mask/ack state, assigns `bcsr_irq_type`, and chains a CPLD status register onto a parent IRQ via `bcsr_csc_handler()`.

Dependencies: devboard BCSR register layout from `bcsr.h`, generic Linux IRQ chip/chained IRQ support, and raw MMIO word access.

Integration role: shared utility used by all DB/PB board files for board control bits, LEDs, reset/power, and external interrupt muxing.

Risks: `bcsr_csc_handler()` dispatches only `__ffs(bisr)` and does not loop over multiple pending CPLD sources; no range validation on `enum bcsr_id` API calls.

Study notes: this file is foundational for understanding all devboard-specific code paths.

## `sources/bpf-next/arch/mips/alchemy/devboards/db1000.c`
Purpose: board support for DB1000/DB1500/DB1100 and PB1100/PB1500 variants, covering identification, PCI, LCD/audio, MMC, SPI GPIO, PCMCIA, and NOR flash registration.

Important symbols/configuration: `db1000_board_setup()` detects supported boards via `BCSR_WHOAMI`; `db1500_map_pci_irq()` and `db1500_pci_setup()` register the PCI host; MMC support (`db1100_mmc_*`) uses GPIO/BCSR for card-detect, write-protect, power, and LEDs; `db1100_spi_info` plus `spi_gpio` software nodes build a bit-banged touch controller bus; `db1000_dev_setup()` switches behavior by board ID and registers PCMCIA sockets plus onboard devices.

Dependencies: BCSR helpers, PROM MAC/board data, many platform drivers (`au1xxx-mmc`, `au1100-lcd`, `alchemy-ac97c`, `spi_gpio`, PCI host), GPIO/pinmux helpers, and `platform.h` helpers for flash/PCMCIA.

Integration role: `db1xxx.c` calls this for the older Au1000/Au1100/Au1500-derived devboards.

Risks: large board-ID switch with duplicated magic GPIO/IRQ values; several `gpio_request()`/`platform_add_devices()`/`clk_*()` paths ignore errors; MMC power logic depends on board-specific BCSR semantics, including an inverted WP bit comment.

Study notes: distinguish CPU-family behavior from board-ID behavior; PB boards often reuse DB logic but with different IRQ/GPIO routing and flash sizes.

## `sources/bpf-next/arch/mips/alchemy/devboards/db1200.c`
Purpose: DBAu1200/PBAu1200 platform glue for CPLD interrupts, NAND, Ethernet, IDE, MMC, LCD, PSC-based I2C/SPI/audio, PCMCIA, and flash.

Important symbols/configuration: `db1200_detect_board()` probes DB1200 vs PB1200 by writable HEXLED test; custom CPLD IRQ numbers start at `AU1000_MAX_INTR + 1`; NAND uses `au1200_nand_cmd_ctrl()`/`db1200_nand_platdata`; MMC code works around broken edge-ack by paired insert/eject threaded IRQs; DIP-switch handling in `db1200_dev_setup()` selects PSC0 I2C vs SPI and PSC1 AC97 vs I2S, updates pinmux/BCSR resets, and changes registered devices accordingly.

Dependencies: BCSR/CPLD IRQ mux, PSC, MMC, smc91x, pata_platform, au1200fb, SPI/I2C board-info APIs, and shared devboard registration helpers.

Integration role: central non-DT board description for DB1200/PB1200, including dynamic device topology based on board switches.

Risks: many hardware behaviors are papered over with workarounds and delays; external configuration via DIP switches means software-visible platform layout is mutable; PB1200 resource fixup hard-fails on CPLD rev <= 3.

Study notes: the file is dense but organized by peripheral blocks. The PSC multiplexing logic is the most important integration point.

## `sources/bpf-next/arch/mips/alchemy/devboards/db1300.c`
Purpose: DBAu1300 board setup for pinmux/GPIO ownership, CPLD IRQ muxing, NAND, Ethernet, PSC audio/I2C, key input, IDE, MMC, LCD, AC97 touchscreen, PCMCIA, and flash.

Important symbols/configuration: `db1300_gpio_pins`/`db1300_dev_pins` describe which multifunction pins become GPIO vs device pins; `db1300_gpio_config()` applies that policy and assigns a DBDMA trigger; external FPGA/CPLD interrupt sources are allocated above `ALCHEMY_GPIC_INT_LAST`; `db1300_dev_setup()` registers CPLD IRQs, board I2C devices, WM97xx helper driver, PSC clock-source selections, USB power bits, CF socket, NOR flash, and the full device list.

Dependencies: Au1300 GPIC/GPIO helpers, BCSR support, PSC/MMC/NAND/LCD/IDE/ethernet platform drivers, PROM Ethernet helper, and a local `wm97xx-touch` platform driver.

Integration role: board-specific complement to the shared Au1300 SoC support in `common/*`; especially important because Au1300 pinmux is much more configurable than earlier chips.

Risks: many raw pin numbers and CPLD IRQ encodings; MMC SD0 is intentionally disabled via `card_inserted() = 0`; `db1300_wm97xx_probe()` depends on optional touchscreen config and uses hardcoded GPIO assignments.

Study notes: start with `db1300_gpio_config()`; it explains most later resource choices and why some pins are routed through GPIO-backed keys or CPLD IRQs.

## `sources/bpf-next/arch/mips/alchemy/devboards/db1550.c`
Purpose: DB1550/PB1550 board support, including pinmux/hardware init, NAND, PSC SPI/I2C/AC97/I2S, PCI IRQ routing, PCMCIA, and flash.

Important symbols/configuration: `db1550_hw_setup()` sets pinfunc bits and performs an extended AC97 reset sequence; `db1550_board_setup()` distinguishes DB vs PB boards and chooses BCSR bases; there are two NAND paths: generic `gen_nand` for DB1550 and `au1550-nand` with runtime bus-width detection for PB1550; PCI IRQ mapping differs between DB and PB via `db1550_map_pci_irq()` vs `pb1550_map_pci_irq()`; `db1550_dev_setup()` configures PSC clocks, registers board-info for SPI/I2C, selects PB vs DB peripheral setup, and registers flash.

Dependencies: BCSR, PSC, NAND, SPI/I2C platform drivers, PCI host device from common board code, and shared PCMCIA/NOR registration helpers.

Integration role: handles the later Au1550 devboards and is invoked both for early board setup and later device setup from `db1xxx.c`.

Risks: PB NAND width logic depends on boot-status bits and board swapboot state; PSC clock comments indicate platdata gaps; PCI setup timing is sensitive enough to require `arch_initcall`.

Study notes: PB1550 diverges more from DB1550 than the file name suggests, especially for NAND and PCMCIA interrupt routing.

## `sources/bpf-next/arch/mips/alchemy/devboards/db1xxx.c`
Purpose: top-level dispatcher that selects the correct DB/PB board support based on CPU type and CPLD board ID.

Important symbols/configuration: `board_type_str()` maps `BCSR_WHOAMI` IDs to human-readable names; `board_setup()` selects one of `db1000_board_setup()`, `db1200_board_setup()`, `db1300_board_setup()`, `db1550_board_setup()` by CPU type and panics on failure; `db1xxx_arch_init()` registers PCI host devices for PCI-capable boards; `db1xxx_dev_init()` sets the machine name and calls the matching board device-setup function.

Dependencies: BCSR access, Alchemy CPU-type detection, and all board-specific setup functions.

Integration role: this is the central bridge from architecture-generic Alchemy bring-up (`setup.c`) to the concrete devboard-specific platform layout.

Risks: depends on `bcsr_read()` being valid after `board_setup()`; any mis-detected board ID can route both PCI and later device registration incorrectly.

Study notes: read this first when tracing boot flow across the devboard subtree.

## `sources/bpf-next/arch/mips/alchemy/devboards/platform.c`
Purpose: shared devboard utilities for console output, power/reset hooks, RTC registration, PCMCIA socket registration, and NOR flash partitioning.

Important symbols/configuration: `prom_putchar()` chooses UART2 on Au1300 and UART0 otherwise; `db1x_late_setup()` installs `pm_power_off`, `_machine_halt`, `_machine_restart`, and registers `rtc-au1xxx`; `db1x_register_pcmcia_socket()` dynamically allocates platform resources for `db1xxx_pcmcia`; `db1x_register_norflash()` creates a `physmap-flash` device with a fixed YAMON-oriented partition scheme and swapboot-aware ordering.

Dependencies: BCSR helpers for power/reset, MTD physmap types, platform bus, PROM/CPU helpers.

Integration role: common support consumed by all devboard files rather than by the Alchemy SoC core.

Risks: `db1x_register_norflash()` always sets `nr_parts = 5` even though it conditionally fills a sixth “User FS” partition when swapped, which looks inconsistent and worth auditing; partition sizes assume a fixed flash top at `0x20000000` and YAMON layout.

Study notes: the NOR flash helper is the most ABI-relevant part because it defines visible MTD partition names/order.

## `sources/bpf-next/arch/mips/alchemy/devboards/platform.h`
Purpose: declares shared devboard helper APIs.

Important symbols/configuration: prototypes for `db1x_register_pcmcia_socket()` and `db1x_register_norflash()`.

Dependencies: `phys_addr_t` and init annotations from kernel headers.

Integration role: used by board files to avoid repeating platform-device construction logic.

Risks: parameter name `pcmcia_attr_len` in the declaration does not match the implementation’s `pcmcia_attr_end`, but the types/order match so it is only a naming inconsistency.

Study notes: minimal header; most real semantics live in `platform.c`.

## `sources/bpf-next/arch/mips/alchemy/devboards/pm.c`
Purpose: optional userspace-facing suspend control for Alchemy devboards through `/sys/power/db1x/*`.

Important symbols/configuration: tracks `db1x_pm_sleep_secs`, `db1x_pm_wakemsk`, `db1x_pm_last_wakesrc`; `db1x_pm_enter()` saves/restores CPLD registers, programs GPIO/timer wake sources, sets `TOYMATCH2`, and calls `au_sleep()`; sysfs attributes expose GPIO0-7 wake bits, timer enable, timeout, raw `wakemsk`, and last wake source; `pm_init()` installs `platform_suspend_ops`.

Dependencies: suspend core, BCSR helpers, Alchemy wake/TOY registers, GPIO wake enable, and the core sleep path from `common/power.c`.

Integration role: example board PM policy layer on top of generic Alchemy suspend primitives.

Risks: interface trusts userspace writes directly into wake-mask policy; wake-mask raw writes are only masked with `0x3f`; BCSR save/restore range depends on whether the board has CPLD interrupt registers.

Study notes: useful for understanding how low-level `au_sleep()` is consumed by board-level suspend orchestration.

## `sources/bpf-next/arch/mips/ath25/Kconfig`
Purpose: Kconfig toggles for ATH25 SoC-family support.

Important symbols/configuration: `SOC_AR5312` and `SOC_AR2315` default `y` under `ATH25`; `PCI_AR2315` depends on `SOC_AR2315`, selects `ARCH_HAS_PHYS_TO_DMA` and `FORCE_PCI`, and defaults `y`.

Dependencies: overall `ATH25` architecture config.

Integration role: controls compilation of SoC-specific objects and PCI support in the ATH25 machine.

Risks: defaults all enabled within `ATH25`, so build size and feature surface are broad unless trimmed elsewhere.

Study notes: `PCI_AR2315` gates the AR2315 PCI host path in `ar2315.c`.

## `sources/bpf-next/arch/mips/ath25/Makefile`
Purpose: Kbuild manifest for ATH25 machine support.

Important symbols/configuration: always builds `board.o prom.o devices.o`; optional `early_printk.o`; SoC-specific `ar5312.o` and `ar2315.o` compiled under corresponding configs.

Dependencies: Kbuild only.

Integration role: organizes common vs per-SoC ATH25 implementation units.

Risks: none beyond normal object selection.

Study notes: confirms split between shared logic (`board.c`, `devices.c`) and SoC backends.

## `sources/bpf-next/arch/mips/ath25/ar2315.c`
Purpose: AR2315/AR2316/AR2317/AR2318 SoC backend for IRQs, memory sizing, restart, clocks, serial, wireless, and optional PCI host setup.

Important symbols/configuration: `ar2315_misc_irq_domain` handles APB “misc” sources; `ar2315_misc_irq_handler()` reads `ISR & IMR`, acks GPIO/watchdog sources, and dispatches through an IRQ domain; `ar2315_irq_dispatch()` prioritizes WLAN0, optional PCI, MISC, then timer; `ar2315_plat_mem_setup()` sizes SDRAM from controller fields, maps reset registers, identifies exact SoC from `SREV`, clears AHB errors, and installs restart hook; `ar2315_sys_clk()` computes clocking from PLL/clock-control fields; `ar2315_arch_init()` sets up serial and PCI host mode for plain AR2315.

Dependencies: register definitions from `ar2315_regs.h`, ATH25 shared helpers (`ath25_find_config`, `ath25_add_wmac`, `ath25_serial_setup`), Linux IRQ domain/core, and MIPS reboot/time glue.

Integration role: one half of the ATH25 SoC split, selected when `is_ar2315()` reports a 4KEc CPU.

Risks: IRQ handler only services one pending misc source per invocation; restart path documents an unimplemented GPIO-reset workaround; clock computation tables encode silicon-specific divisors and deserve validation against datasheets.

Study notes: the PCI host init block is tightly scoped to `ath25_soc == ATH25_SOC_AR2315`, not later AR2316/17/18 variants.

## `sources/bpf-next/arch/mips/ath25/ar2315.h`
Purpose: conditional declarations for the AR2315 backend.

Important symbols/configuration: exposes `ar2315_arch_init_irq`, `ar2315_init_devices`, `ar2315_plat_time_init`, `ar2315_plat_mem_setup`, `ar2315_arch_init`; provides empty inline stubs when `CONFIG_SOC_AR2315` is off.

Dependencies: Kconfig symbol `CONFIG_SOC_AR2315`.

Integration role: lets shared ATH25 code call backend hooks without pervasive `#ifdef`s.

Risks: none.

Study notes: mirrors the structure of `ar5312.h`.

## `sources/bpf-next/arch/mips/ath25/ar2315_regs.h`
Purpose: register/bitfield/IRQ/address definitions for AR2315+ SoCs.

Important symbols/configuration: defines CPU IRQ mapping, misc IRQ numbering, MMIO base addresses, reset/clock/PCI/AHB/watchdog/timer/local-bus register offsets, and field masks/shifts used by `ar2315.c`.

Dependencies: consumed directly by backend code; no executable logic here.

Integration role: ABI-style hardware contract for the AR2315 backend.

Risks: macro typo-like issue: `AR2315_RESET_SYSTEM` is built from bare `RESET_COLD_*` names rather than `AR2315_RESET_COLD_*`, which looks suspicious in isolation and merits checking against surrounding headers/preprocessor context.

Study notes: this header is essential for auditing clock and PCI setup math in `ar2315.c`.

## `sources/bpf-next/arch/mips/ath25/ar5312.c`
Purpose: AR5312/AR2312/AR2313 SoC backend for IRQs, flash, board/radio config discovery hookup, restart, clock calculation, memory sizing, and serial.

Important symbols/configuration: `ar5312_misc_irq_domain`/`ar5312_misc_irq_handler()` manage misc sources on CPU IP6; `ar5312_flash_init()` reads flash width from controller config and registers a `physmap-flash`; `ar5312_init_devices()` calls `ath25_find_config()`, derives SoC subtype from CPU revision and board flags, registers flash, and conditionally adds WMAC devices; `ar5312_cpu_frequency()` derives CPU freq from PLL fields unless boot ROM populated `SCRATCH`.

Dependencies: `ar5312_regs.h`, shared ATH25 helpers, Linux IRQ domains/platform bus, and MIPS reboot/time glue.

Integration role: the second ATH25 SoC backend, selected on non-4KEc CPUs.

Risks: SoC identification mixes CPU rev checks and board-config flags; flash controller setup assumes an 8MB window and aliases smaller flashes; misc IRQ handler only dispatches one pending source and only explicitly clears timer by reading the timer register.

Study notes: unlike AR2315, flash registration is part of the SoC backend because flash layout is central to board/radio config discovery.

## `sources/bpf-next/arch/mips/ath25/ar5312.h`
Purpose: conditional declarations for the AR5312 backend.

Important symbols/configuration: declares `ar5312_arch_init_irq`, `ar5312_init_devices`, `ar5312_plat_time_init`, `ar5312_plat_mem_setup`, `ar5312_arch_init`, with stubbed no-ops when disabled.

Dependencies: `CONFIG_SOC_AR5312`.

Integration role: shared ATH25 frontend calls these hooks via simple inlines.

Risks: none.

Study notes: standard backend header pattern.

## `sources/bpf-next/arch/mips/ath25/ar5312_regs.h`
Purpose: register and bitfield definitions for AR5312/AR2312/AR2313 hardware blocks.

Important symbols/configuration: CPU/misc IRQ numbering, address map for WLAN/ENET/SDRAM/flash/GPIO/reset, reset/timer/clock/watchdog fields, flash-controller geometry/width fields, and SDRAM address-check fields used for RAM sizing.

Dependencies: backend-only hardware contract header.

Integration role: feeds both `ar5312.c` and `early_printk.c`.

Risks: duplicated `AR5312_CLOCKCTL1_*` definitions appear twice for AR5312/AR2312, which is benign but noisy; comments note unsupported 32-bit flash width and other hardware caveats.

Study notes: pairing this with `ar5312_cpu_frequency()` and `ar5312_flash_init()` makes the bitfield usage easy to verify.

## `sources/bpf-next/arch/mips/ath25/board.c`
Purpose: shared ATH25 machine frontend for config-data discovery, generic boot hooks, memory/time/IRQ dispatch handoff, and machine halt behavior.

Important symbols/configuration: `ath25_irq_dispatch` function pointer is populated by SoC backend; `ath25_find_config()` scans flash for board config and radio data, copies them to RAM, and repairs obviously broken board data when possible; `plat_mem_setup()`, `plat_time_init()`, and `arch_init_irq()` delegate to `ar5312` or `ar2315` backends; `plat_irq_dispatch()` calls the backend dispatcher.

Dependencies: both SoC backends, ATH25 board-data structures, raw flash MMIO scanning, and MIPS setup hooks.

Integration role: top-level ATH25 architecture entry; everything else hangs off this selection layer.

Risks: flash heuristics for broken board data and radio-data offsets are conservative but not authoritative; recovered MAC addresses may be randomized if board data is empty; `ath25_halt()` just disables IRQs and becomes unreachable.

Study notes: `ath25_find_config()` is the key non-DT board-discovery mechanism and affects WMAC registration and MAC address population.

## `sources/bpf-next/arch/mips/ath25/devices.c`
Purpose: shared ATH25 platform-device and serial setup layer.

Important symbols/configuration: global `ath25_board` and `ath25_soc`; static `ath25_wmac[]` platform devices share board config as `platform_data`; `get_system_type()` returns SoC-specific strings; `ath25_serial_setup()` performs `early_serial_setup()` when console support is enabled; `ath25_add_wmac()` fills resources and registers a WMAC device; `ath25_register_devices()`/`ath25_arch_init()` delegate to the active SoC backend.

Dependencies: Linux platform bus and 8250 early console setup, plus both ATH25 SoC backends.

Integration role: common device-registration layer between board-discovery logic and SoC-specific resource selection.

Risks: `ath25_wmac[nr]` indexing assumes callers only use 0 or 1; platform data is shared mutable global state.

Study notes: this file is intentionally thin; real resource decisions come from `ar5312.c` or `ar2315.c`.

## `sources/bpf-next/arch/mips/ath25/devices.h`
Purpose: shared ATH25 declarations and helpers.

Important symbols/configuration: `ATH25_REG_MS()` field extractor; `ATH25_IRQ_CPU_CLOCK`; `enum ath25_soc_type`; externs for `ath25_soc`, `ath25_board`, `ath25_irq_dispatch`; helpers `is_ar2315()` and `is_ar5312()`.

Dependencies: current CPU type from `current_cpu_data`.

Integration role: common interface header for ATH25 sources.

Risks: `is_ar2315()` uses `CPU_4KEC` as the sole selector, so backend choice is tightly coupled to CPU-core identity.

Study notes: read this before the ATH25 backend files to understand the split.

## `sources/bpf-next/arch/mips/ath25/early_printk.c`
Purpose: extremely early UART output for ATH25 before the regular serial driver is up.

Important symbols/configuration: `prom_putchar()` lazily chooses `AR2315_UART0_BASE` or `AR5312_UART0_BASE` by backend, then polls `UART_LSR_THRE` and writes `UART_TX` with 32-bit MMIO accesses.

Dependencies: UART register definitions, `is_ar2315()`, and KSEG1 uncached MMIO.

Integration role: optional `CONFIG_EARLY_PRINTK` path used during very early boot/debug.

Risks: busy-wait only, no timeout; assumes 32-bit spaced UART register layout for both SoC families.

Study notes: tiny but important when debugging board bring-up before interrupts/clocks are fully configured.

## `sources/bpf-next/arch/mips/ath25/prom.c`
Purpose: stub PROM init for ATH25.

Important symbols/configuration: empty `prom_init()`.

Dependencies: none beyond boot hook signature.

Integration role: satisfies MIPS PROM interface while ATH25 board discovery happens elsewhere from flash, not firmware args.

Risks: none.

Study notes: the absence of firmware parsing is itself informative for this platform family.

## `sources/bpf-next/arch/mips/ath79/Kconfig`
Purpose: Kconfig feature matrix for ATH79 SoC subfamilies and PCI support.

Important symbols/configuration: defines hidden bools for `SOC_AR71XX`, `SOC_AR724X`, `SOC_AR913X`, `SOC_AR933X`, `SOC_AR934X`, `SOC_QCA955X`; selects `HAVE_PCI`/`PCI_AR724X` where relevant; `PCI_AR724X` is a separate bool.

Dependencies: gated by outer `if ATH79`.

Integration role: selects which ATH79 hardware blocks and optional PCI support are compiled in.

Risks: these are `def_bool n`, so enablement must come from higher-level config/selectors.

Study notes: this subset only shows clock/common Kbuild, not the full ATH79 machine.

## `sources/bpf-next/arch/mips/ath79/Makefile`
Purpose: Kbuild manifest for ATH79 core support included in this subset.

Important symbols/configuration: always builds `prom.o setup.o common.o clock.o`; optional `early_printk.o`.

Dependencies: Kbuild only.

Integration role: places `clock.o` alongside other ATH79 core units not shown here.

Risks: none.

Study notes: this subset’s executable logic is only `clock.c`; other referenced objects are outside the prompt.

## `sources/bpf-next/arch/mips/ath79/clock.c`
Purpose: clock-provider implementation for multiple ATH79/QCA MIPS SoC families, computing CPU/DDR/AHB/reference/MDIO clocks from PLL and bootstrap registers and exposing them through the common clock framework and DT.

Important symbols/configuration: `clks[]`/`clk_data` store the onecell provider; `ath79_set_clk()` and `ath79_set_ff_clk()` register fixed-rate and fixed-factor clocks; per-family init routines (`ar71xx_clocks_init`, `ar724x_clocks_init`, `ar933x_clocks_init`, `ar934x_clocks_init`, `qca953x_clocks_init`, `qca955x_clocks_init`, `qca956x_clocks_init`) decode different PLL layouts; `ath79_clocks_init_dt()` chooses the backend from compatible strings and registers the DT clock provider via `CLK_OF_DECLARE`.

Dependencies: Linux clk/OF frameworks, SoC reset/PLL register headers from `mach-ath79`, and helper `ath79_reset_rr()` from the unseen common code.

Integration role: early DT-driven clock tree setup for ATH79; downstream drivers consume named clocks like `"cpu"`, `"ahb"`, `"ref"`, and `"mdio"`.

Risks: PLL math is highly SoC-specific and packed with fractional-divider details; some rates are inferred from bootstrap strap pins and undocumented local PLL registers; error handling is limited to panics/logs during provider setup.

Study notes: the file is structured by SoC family. The most useful study path is to compare how later QCA parts moved from simple fixed-factor formulas to explicit fractional PLL reconstruction.
