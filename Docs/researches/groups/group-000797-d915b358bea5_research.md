## `sources/bpf-next/arch/mips/ralink/of.c`
- Purpose: early Ralink/MTMIPS platform setup from devicetree. It remaps system-controller and memory-controller MMIO, loads the built-in FDT, registers buses, and finalizes RAM discovery.
- Key symbols: exported `rt_sysc_membase`, private `rt_memc_membase`, `mtmips_memc_match[]`, `mtmips_sysc_match[]`, `mtmips_of_remap_node()`, `ralink_of_remap()`, `plat_mem_setup()`, `plat_of_setup()`.
- Dependencies/integration: relies on OF/FDT helpers (`get_fdt`, `__dt_setup_arch`, `early_init_dt_scan_memory`, `__dt_register_buses`), `soc_info` from `common.h`, and memblock APIs. `arch_initcall(plat_of_setup)` binds platform bus discovery to `soc_info.compatible` and `"palmbus"`.
- Risks/study notes: most failures are hard `panic()`s, so DT compatibility/resource mismatches are fatal. Memory sizing falls back through `soc_info.mem_detect`, fixed `mem_size`, or probing bounds; that makes `soc_info` population in SoC-specific code central to boot correctness.

## `sources/bpf-next/arch/mips/ralink/prom.c`
- Purpose: firmware-facing PROM entry point for Ralink MIPS boards. It initializes SoC identity and reconstructs the kernel command line from firmware argv.
- Key symbols: global `struct ralink_soc_info soc_info`, exported `enum ralink_soc_type ralink_soc`, `get_system_type()`, `prom_init_cmdline()`, `prom_init()`.
- Dependencies/integration: `prom_init()` calls SoC-specific `prom_soc_init(&soc_info)` supplied by one of the Ralink SoC files, then appends firmware arguments into `arcs_cmdline` using `fw_arg0..3`, `KSEG1ADDR`, and `CPHYSADDR`.
- Risks/study notes: command-line parsing trusts firmware-provided argc/argv layout and only lightly validates pointers. `soc_info.sys_type` must be filled before `get_system_type()` becomes useful.

## `sources/bpf-next/arch/mips/ralink/reset.c`
- Purpose: installs the machine restart path for Ralink systems by driving the system reset register.
- Key symbols: `SYSC_REG_RESET_CTRL`, `RSTCTL_RESET_PCI`, `RSTCTL_RESET_SYSTEM`, `ralink_restart()`, `mips_reboot_setup()`.
- Dependencies/integration: uses `rt_sysc_m32()` / `rt_sysc_w32()` from the Ralink register helpers and assigns `_machine_restart` at `arch_initcall` time.
- Risks/study notes: restart behavior is board-global and unconditional once installed. PCI reset is conditional on `CONFIG_PCI`; the code disables local IRQs and assumes the write to reset control never returns.

## `sources/bpf-next/arch/mips/ralink/rt288x.c`
- Purpose: SoC-identification and basic memory-geometry setup for RT2880-class Ralink chips.
- Key symbols: `rt2880_get_soc_name0/1()`, `rt2880_soc_valid()`, `rt2880_get_soc_id/ver/rev()`, `rt2880_soc_dev_init()`, `prom_soc_init()`, `soc_info_ptr`.
- Dependencies/integration: reads chip ID registers directly from `RT2880_SYSC_BASE`, fills `soc_info` fields (`compatible`, `sys_type`, memory bounds), sets global `ralink_soc`, and registers a `soc_device` with `soc_device_register()`.
- Risks/study notes: unknown IDs are fatal via `panic()`. MMIO reads use fixed physical bases rather than the later DT remap path, so bring-up assumes these early addresses are always valid.

## `sources/bpf-next/arch/mips/ralink/rt305x.c`
- Purpose: SoC detection for RT3050/3052/3350/3352/5350 families plus DRAM sizing for variants that expose it in system config.
- Key symbols: variant validators `rt3052_soc_valid()` etc., `rt305x_get_soc_name()`, `rt5350_get_mem_size()`, `rt305x_get_soc_id_name()`, `rt305x_soc_dev_init()`, `prom_soc_init()`.
- Dependencies/integration: reads `RT305X_SYSC_BASE` registers, uses `read_c0_config1()` to distinguish RT3050 vs RT3052, fills `soc_info` compatible string and either fixed `mem_size` or probe bounds, and registers a `soc_device`.
- Risks/study notes: RT3050/RT3052 selection is a cache-layout heuristic, so it is worth verifying against hardware docs. `rt5350_get_mem_size()` panics on unknown DRAM-size encodings.

## `sources/bpf-next/arch/mips/ralink/rt3883.c`
- Purpose: RT3883-specific SoC identification and RAM bounds setup.
- Key symbols: `rt3883_get_soc_name0/1()`, `rt3883_soc_valid()`, `rt3883_get_soc_id/ver/rev()`, `rt3883_soc_dev_init()`, `prom_soc_init()`.
- Dependencies/integration: uses RT3883-specific register offsets, fills `soc_info.compatible/sys_type/mem_*`, sets `ralink_soc = RT3883_SOC`, and publishes a Linux `soc_device`.
- Risks/study notes: invalid chip signatures are fatal. Version/revision formatting differs from RT288x/RT305x (`ver`/`eco` wording), so user-visible SoC strings are file-specific.

## `sources/bpf-next/arch/mips/ralink/timer-gic.c`
- Purpose: platform time init path used on the GIC/devicetree flow for Ralink boards.
- Key symbols: `plat_time_init()`.
- Dependencies/integration: calls `ralink_of_remap()` first, then `of_clk_init(NULL)` and generic `timer_probe()`. This is the handoff from arch code into OF clock/timer drivers.
- Risks/study notes: it assumes the DT clock tree and timer nodes are sufficient once core MMIO bases are mapped; there is no local fallback path here.

## `sources/bpf-next/arch/mips/ralink/timer.c`
- Purpose: built-in platform driver for the `"ralink,rt2880-timer"` block. It requests the timer IRQ, programs periodic mode, and enables the hardware.
- Key symbols: `struct rt_timer`, register/bit macros, `rt_timer_irq()`, `rt_timer_request()`, `rt_timer_config()`, `rt_timer_enable()`, `rt_timer_probe()`, `rt_timer_driver`.
- Dependencies/integration: probes from OF via `builtin_platform_driver`, gets an MMIO resource and clock, computes `timer_freq = clk_rate / TMR0CTL_PRESCALE_DIV`, and is discovered through `timer_probe()` in `timer-gic.c`.
- Risks/study notes: `rt_timer_probe()` ignores the return value of `rt_timer_request()`, so probe can succeed even if the IRQ request failed. The interrupt handler only reloads/acks the timer; there is no visible clockevent hookup in this file, so its broader consumer path is worth tracing elsewhere.

## `sources/bpf-next/arch/mips/rb532/Makefile`
- Purpose: build manifest for RB532 board support.
- Key symbols/configuration: always builds `irq.o time.o setup.o prom.o gpio.o devices.o`; `serial.o` is conditional on `CONFIG_SERIAL_8250_CONSOLE`.
- Dependencies/integration: the object list shows RB532 bring-up is split into PROM, IRQ, GPIO, device registration, timing, and setup layers.
- Risks/study notes: `serial.o` being console-gated means early UART support differs depending on console config, while the platform `serial8250` device still exists in `devices.c`.

## `sources/bpf-next/arch/mips/rb532/devices.c`
- Purpose: RB532 platform-device registration for Ethernet, CF, NAND, LEDs, watchdog, UART, and the button device, plus latch control for board glue logic.
- Key symbols: exported `set_latch_u5()` / `get_latch_u5()`, platform resources/devices for `korina`, `pata-rb532-cf`, NAND (`nand0_info`), `rb532-led`, `rc32434_wdt`, `serial8250`, `rb532-button`, and `plat_setup_devices()`.
- Dependencies/integration: reads hardware base/size values from board control registers, maps device controller 3 into `dev3.base`, registers a GPIO software node used by NAND/button property tables, and parses `kmac=` under `CONFIG_NET`.
- Risks/study notes: `rb532_devs[]` is `{ korina, cf_slot0, rb532_led, rb532_uart, rb532_wdt }`, but the CF-disable path writes `rb532_devs[2] = NULL` while the comment says “disable cf_slot0”; visible code would null the LED entry, not CF. Error unwinding is also partial: lookup tables, software nodes, and already-registered devices are not cleaned up on later failures.

## `sources/bpf-next/arch/mips/rb532/gpio.c`
- Purpose: GPIO controller driver for the RB532/RC32434 GPIO block, plus a few exported helpers for IRQ/pinmux configuration.
- Key symbols: `struct rb532_gpio_chip`, `rb532_set_bit()`, `rb532_gpio_get/set/direction_*()`, `rb532_gpio_to_irq()`, exported `rb532_gpio_set_ilevel()`, `rb532_gpio_set_istat()`, `rb532_gpio_set_func()`, `rb532_gpio_init()`.
- Dependencies/integration: direct-register driver built on `gpio_chip`, ioremaps the fixed GPIO region, and maps GPIO IRQs into the platform’s interrupt numbering scheme with `8 + 4 * 32 + gpio`.
- Risks/study notes: `gpiochip_add_data()` return status is ignored. Register updates serialize with `local_irq_save()` rather than a shared lock, which is simple but worth checking against SMP/RT assumptions.

## `sources/bpf-next/arch/mips/rb532/irq.c`
- Purpose: interrupt-controller implementation for the RC32434-based RB532 platform, including GPIO IRQ polarity control.
- Key symbols: `struct intr_group intr_group[]`, `rb532_enable_irq()`, `rb532_disable_irq()`, `rb532_mask_and_ack_irq()`, `rb532_set_type()`, `rc32434_irq_type`, `arch_init_irq()`, `plat_irq_dispatch()`.
- Dependencies/integration: uses fixed group masks and KSEG1-mapped controller registers, ties GPIO-trigger configuration into `rb532_gpio_set_ilevel/istat()`, and installs `handle_level_irq` for all platform IRQs.
- Risks/study notes: dispatch chooses one highest-priority pending source via `fls()`, so simultaneous interrupts are serviced one at a time by repeated exceptions. GPIO type-setting only supports the small mapped GPIO subset and only level-high/level-low.

## `sources/bpf-next/arch/mips/rb532/prom.c`
- Purpose: PROM-side command-line parsing and RAM registration for RouterBoard 500.
- Key symbols: exported `idt_cpu_freq`, `prom_setup_cmdline()`, `prom_init()`, tag helpers `match_tag()` / `tag2ul()`, `ddr_reg[]`.
- Dependencies/integration: parses firmware argv for CPU frequency and board type, updates `mips_machtype`, merges firmware args into `arcs_cmdline`, maps the DDR register block, and adds RAM to memblock.
- Risks/study notes: the memory calculation uses the addresses of fields inside the mapped `struct ddr_ram` (`&ddr->ddrbase`, `&ddr->ddrmask`) rather than visibly reading register contents; that is a strong study point to verify against the struct definition and hardware ABI. Failure to map DDR only logs and returns.

## `sources/bpf-next/arch/mips/rb532/serial.c`
- Purpose: early serial-port setup for the on-chip UART.
- Key symbols: `rb532_uart` `struct uart_port`, `setup_serial_port()`.
- Dependencies/integration: uses `early_serial_setup()`, fixed KSEG1 UART mapping, and `idt_cpu_freq` as `uartclk`. Registered by `arch_initcall`.
- Risks/study notes: this is early-console plumbing only; later runtime UART registration is separately done through the `serial8250` platform device in `devices.c`.

## `sources/bpf-next/arch/mips/rb532/setup.c`
- Purpose: board-level machine setup: restart/halt hooks, PCI register mapping, and a small amount of host bridge configuration.
- Key symbols: exported `pci_reg`, `rb_machine_restart()`, `rb_machine_halt()`, `plat_mem_setup()`, `get_system_type()`.
- Dependencies/integration: maps `PCI0_BASE_ADDR`, clears bits in `pci_reg->pcic`, optionally unmasks PCI interrupts via `epld_mask`, sets `_machine_restart`, `_machine_halt`, and `pm_power_off`.
- Risks/study notes: the PCI config mask `0xFFFFFF7` is a magic constant and needs hardware context to interpret. The restart path jumps to the reset vector after poking `RST`, so any failure there is unrecoverable.

## `sources/bpf-next/arch/mips/rb532/time.c`
- Purpose: computes the MIPS high-precision timer frequency from the known CPU clock and board multiplier.
- Key symbols: `cal_r4koff()`, `plat_time_init()`, external `idt_cpu_freq`.
- Dependencies/integration: sets global `mips_hpt_frequency` and relies on the generic MIPS timer framework afterward.
- Risks/study notes: no independent clock calibration exists here; correct timing depends entirely on `idt_cpu_freq` having been parsed correctly from firmware.

## `sources/bpf-next/arch/mips/sgi-ip22/Makefile`
- Purpose: build manifest for SGI IP22 platform support.
- Key symbols/configuration: always builds memory/HPC/interrupt/time/reset/setup/GIO/platform support; `ip22-berr.o`, `ip28-berr.o`, and `ip22-eisa.o` are configuration-gated by `CONFIG_SGI_IP22`, `CONFIG_SGI_IP28`, and `CONFIG_EISA`.
- Dependencies/integration: the split between `ip22-berr.o` and `ip28-berr.o` shows bus-error handling is board/revision-specific.
- Risks/study notes: EISA support is optional and isolated; IP22 and IP28 share much of the platform but not all fault handling.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-berr.c`
- Purpose: baseline IP22 bus-error reporting and trap integration.
- Key symbols: saved error registers (`cpu_err_stat`, `gio_err_stat`, etc.), `save_and_clear_buserr()`, `print_buserr()`, `ip22_be_interrupt()`, `ip22_be_handler()`, `ip22_be_init()`.
- Dependencies/integration: consumes globals initialized by other IP22 code (`sgimc`, `sgioc`, `sgint`, `hpc3c0`), installs a MIPS bus-error handler with `mips_set_be_handler()`, and escalates fatal cases through `die_if_kernel()` / `force_sig(SIGBUS)`.
- Risks/study notes: the interrupt path is intentionally fatal after logging. Error-state registers are cleared immediately after snapshotting, so later debugging must rely on the captured software copies.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-eisa.c`
- Purpose: minimal EISA-bus discovery and interrupt-cascade support for Indigo2.
- Key symbols: `decode_eisa_sig()`, `ip22_eisa_intr()`, `ip22_eisa_init()`, EIU register constants.
- Dependencies/integration: talks directly to EISA/8259/MC/IOC hardware, probes up to four slots, initializes the EISA interrupt unit and i8259 cascade, and requests `SGI_EISA_IRQ`.
- Risks/study notes: comments explicitly call support “very basic” and PIO-only. The interrupt handler trusts `EIU_INTRPT_ACK` to return a valid ISA/EISA IRQ and falls back to explicit PIC EOIs if not.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-gio.c`
- Purpose: implements the IP22 GIO bus as a Linux `bus_type`, probes slot contents, and registers discovered GIO devices.
- Key symbols: `gio_bus_type`, `gio_match_device()`, exported `gio_dev_get/put`, `gio_device_register/unregister`, `gio_register_driver/unregister_driver`, `gio_set_master()`, `ip22_check_gio()`, `ip22_gio_init()`.
- Dependencies/integration: uses DBE-safe probing (`get_dbe`) against GIO slots, manipulates `sgimc->giopar` for bus width/mastering, exposes sysfs attrs (`modalias`, `name`, `id`), and requests a GIO bus resource window.
- Risks/study notes: slot identification is heuristic for some devices (fake Newport/GR2 IDs, mystery-register probe). `sgimc->giopar` updates are direct and global, so ordering with other GIO setup matters.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-hpc.c`
- Purpose: early mapping and initialization of the HPC3 and IOC/INT ASICs.
- Key symbols: exported globals `hpc3c0`, `hpc3c1`, `sgioc`, writable shadow bytes `sgi_ioc_reset`, `sgi_ioc_write`, `sgihpc_init()`.
- Dependencies/integration: ioremaps both HPC3 chips, derives `sgioc` and `sgint`, identifies FullHouse vs Guiness, sets `system_type`, and programs initial IOC reset/write registers.
- Risks/study notes: the file assumes `ioremap` “can’t fail” and does not check return values. Many later IP22 files depend on these globals being initialized first.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-int.c`
- Purpose: interrupt-controller support for the INT2/INT3 ASICs used on Indy/Indigo2.
- Key symbols: `sgint`, local IRQ chips (`ip22_local0_irq_type` … `ip22_local3_irq_type`), dispatch helpers `indy_local0_irqdispatch()` / `indy_local1_irqdispatch()`, `plat_irq_dispatch()`, `arch_init_irq()`.
- Dependencies/integration: programs the various mask registers in `sgint`, builds 256-entry mask-to-IRQ lookup tables, installs CPU IRQ handling with `mips_cpu_irq_init()`, and optionally initializes EISA on FullHouse.
- Risks/study notes: dispatch only services one source per exception. The INT2 “fifo full” workaround is visible in `indy_local0_irqdispatch()`, which falls back to IRQ 0 when status latching fails.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-mc.c`
- Purpose: SGI memory-controller initialization, error-control setup, GIO arbitration configuration, and memory-bank probing.
- Key symbols: exported `sgimc`, `probe_memory()`, `sgimc_init()`, `prom_cleanup()` for IP28.
- Dependencies/integration: ioremaps the MC, configures watchdog/parity/write-buffer/divider/GIO arbitration registers, and adds RAM via memblock on platforms where PROM does not provide all memory.
- Risks/study notes: the file contains substantial hardware magic and explicit ordering requirements; the comment warns `sgihpc_init()` must run before `sgimc_init()`. Non-IP28 parity settings are enabled aggressively.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-nvram.c`
- Purpose: low-level NVRAM/EEPROM read support for IP22 systems.
- Key symbols: serial EEPROM opcodes/bits, `eeprom_cs_on/off`, `eeprom_cmd()`, exported `ip22_eeprom_read()`, exported `ip22_nvram_read()`.
- Dependencies/integration: bit-bangs the EEPROM through `hpc3c0->eeprom` on FullHouse, or reads BBRAM bytes on Guiness. Other platform code uses this for MAC-address discovery.
- Risks/study notes: it relies on delay loops and raw register twiddling with no locking, so concurrent access would be problematic. The EEPROM path is intentionally early/standalone.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-platform.c`
- Purpose: registers platform devices for on-board SCSI, Ethernet, audio, buttons, RTC, and serial on IP22 systems.
- Key symbols: `sgiwd93_*` devices/data, `sgiseeq_*` devices/data, `sgi_hal2_devinit()`, `sgi_button_devinit()`, `sgi_ds1286_devinit()`, `sgi_zilog_devinit()`.
- Dependencies/integration: pulls register pointers from `hpc3c0/hpc3c1`, reads MAC addresses from NVRAM/EEPROM, and emits a set of platform devices consumed by generic SGI drivers.
- Risks/study notes: error handling is per-device and mostly non-transactional. The second Ethernet path mutates `sgimc->giopar` and HPC3 registers directly to bring up the mezzanine NIC.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-reset.c`
- Purpose: front-panel power-button handling, restart/halt/poweroff hooks, panic blinking, and shutdown grace-period timers.
- Key symbols: `sgi_machine_power_off()`, `sgi_machine_restart()`, `sgi_machine_halt()`, timers `power_timer`, `blink_timer`, `debounce_timer`, `panel_int()`, `panic_event()`, `reboot_setup()`.
- Dependencies/integration: uses RTC watchdog/alarm registers in `hpc3c0`, IOC panel/reset registers, SGINT power IRQ status, CAD signaling via `kill_cad_pid()`, and panic notifier registration.
- Risks/study notes: state is tracked in simple globals (`machine_state`) with timer/IRQ interaction. FullHouse vs Guiness panel semantics differ and the code notes at least one TODO in blink handling.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-setup.c`
- Purpose: top-level IP22 platform setup sequence.
- Key symbols: `plat_mem_setup()`.
- Dependencies/integration: assigns `board_be_init = ip22_be_init`, initializes HPC and MC, optionally enables board cache, maps the EISA I/O port window, and chooses serial vs ARC console based on ARCS environment variables.
- Risks/study notes: this is the ordering hub for IP22 boot, so its call sequence is important. Console selection depends on firmware strings and may route to ARC even when graphics is absent.

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-time.c`
- Purpose: calibrates the r4k timer using the SGINT 8254-compatible counter and sets up platform timing.
- Key symbols: `dosample()`, `plat_time_init()`, `indy_8254timer_irq()`.
- Dependencies/integration: manipulates `sgint->tcword/tcnt2`, sets `mips_hpt_frequency`, and enables `setup_pit_timer()` on FullHouse.
- Risks/study notes: the code explicitly uses the 8254 block only for calibration because interrupt-driven use is buggy. The fallback 8254 IRQ handler treats unexpected timer interrupts as a serious problem and drops into PROM.

## `sources/bpf-next/arch/mips/sgi-ip22/ip28-berr.c`
- Purpose: enhanced IP28 bus-error diagnosis that tries to distinguish fatal hardware faults from speculative or DMA-induced asynchronous errors.
- Key symbols: counters `count_be_*`, `debug_be_interrupt`, large state snapshots (`hpc3`, `cache_tags`), `save_cache_tags()`, `print_cache_tags()`, `ip28_be_interrupt()`, `ip28_be_handler()`, `ip28_show_be_info()`, `debug_be_setup()`.
- Dependencies/integration: deeply tied to SGIMC/HPC3/IP28 cache layout, installed via `ip22_be_init()`, and optionally enabled for extra logging with the `ip28_debug_be` boot parameter.
- Risks/study notes: the recovery heuristics are complex and hardware-specific. This is one of the most diagnosis-heavy files in the subset; tracing why a fault becomes `MIPS_BE_DISCARD` vs `MIPS_BE_FATAL` is a good study target.

## `sources/bpf-next/arch/mips/sgi-ip27/Kconfig`
- Purpose: configuration surface for SGI IP27 node-addressing mode and mapped/replicated kernel text.
- Key symbols/configuration: choice between `SGI_SN_M_MODE` and `SGI_SN_N_MODE`; `MAPPED_KERNEL`; `REPLICATE_KTEXT` selecting `MAPPED_KERNEL`.
- Dependencies/integration: these options are consumed by IP27 init/memory/replication code, especially mode validation and kernel text replication.
- Risks/study notes: M/N mode is a build-time contract with hardware configuration; the runtime code later panics if the kernel was built for the wrong mode.

## `sources/bpf-next/arch/mips/sgi-ip27/Makefile`
- Purpose: build manifest for SGI IP27 support.
- Key symbols/configuration: always builds core platform, NUMA, interrupt, timer, reset, NMI, and Xtalk files; `ip27-console.o` depends on `CONFIG_EARLY_PRINTK`, `ip27-smp.o` on `CONFIG_SMP`.
- Dependencies/integration: highlights that KL config, NUMA memory, and Xtalk are all first-class parts of IP27 bring-up.
- Risks/study notes: none beyond normal build selection; it is a concise map of the subsystem split.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-berr.c`
- Purpose: IP27 Hub bus-error trap handler and setup.
- Key symbols: `dump_hub_information()`, `ip27_be_handler()`, `ip27_be_init()`.
- Dependencies/integration: reads local Hub PI error registers, prints register/TLB state, installs via `mips_set_be_handler()`, and programs Hub error masking/checking registers during init.
- Risks/study notes: except for fixup cases, the handler never recovers; it prints diagnostics then spins. This is intentionally minimal compared with IP28.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-common.h`
- Purpose: shared declarations for IP27 platform code.
- Key symbols: `master_nasid`, init helpers (`cpu_node_probe`, `hub_rtc_init`, `install_ipi`, `per_cpu_init`, `replicate_kernel_text`, etc.), `ip27_smp_ops`.
- Dependencies/integration: ties together init, timer, NUMA, NMI, reboot, and SMP files.
- Risks/study notes: header only; useful as a map of cross-file responsibilities.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-console.c`
- Purpose: early console output for IP27 through the IOC3 UART described by KL config.
- Key symbols: `console_uart()`, `prom_putchar()`, `IOC3_CLK`, `IOC3_FLAGS`.
- Dependencies/integration: chooses the console node via `master_nasid` or current NASID and dereferences `KL_CONFIG_CH_CONS_INFO(nasid)->memory_base`.
- Risks/study notes: entirely polling-based. Console access depends on firmware configuration data remaining valid.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-init.c`
- Purpose: core IP27 initialization for per-hub/per-CPU setup, mode validation, SMP registration, and PROM entry.
- Key symbols: `master_nasid`, `sn_cpu_info[]`, `per_hub_init()`, `per_cpu_init()`, `plat_mem_setup()`, `get_system_type()`, `prom_init()`.
- Dependencies/integration: registers `ip27_smp_ops`, installs reboot hooks, initializes Hub timeout/RTC state, copies exception vectors to nonzero nodes, validates M-vs-N mode against Kconfig, and delegates memory setup to `prom_meminit()`.
- Risks/study notes: node-local exception-vector copying and CALIAS switching are central here. The mode check is fatal on mismatch, so configuration errors surface very early.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-irq.c`
- Purpose: Hub interrupt-domain implementation for IP27, including affinity routing and chained handlers for the two Hub pending registers.
- Key symbols: `struct hub_irq_data`, `hub_irq_map`, per-CPU `irq_enable_mask`, `alloc_level()`, `enable_hub_irq()`, `set_affinity_hub_irq()`, domain ops, `ip27_do_irq_mask0/1()`, `install_ipi()`, `arch_init_irq()`.
- Dependencies/integration: creates the default IRQ domain, maps Hub pending lines onto Linux IRQs, handles scheduler/call-function IPIs specially, and writes remote Hub mask registers for affinity.
- Risks/study notes: `hub_domain_free()` frees `chip_data` but does not visibly clear the allocated bit in `hub_irq_map`, so hwirq levels may leak across free/realloc cycles. Both pending handlers service a single source per invocation.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-klconfig.c`
- Purpose: helpers for traversing SGI KL configuration firmware data structures.
- Key symbols: `find_component()`, `find_first_component()`, `find_lboard()`, `find_lboard_class()`.
- Dependencies/integration: used by CPU discovery, NUMA topology, Xtalk probing, and console selection code that read SGI firmware inventory.
- Risks/study notes: pointer validity is only lightly checked. The helpers are simple but foundational because much of IP27 enumerates hardware from KL config rather than probing registers directly.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-klnuma.c`
- Purpose: kernel-text replication policy and per-node kernel-address metadata for NUMA IP27 systems.
- Key symbols: `ktext_repmask`, `setup_replication_mask()`, `set_ktext_source()`, `copy_kernel()`, `replicate_kernel_text()`, `node_getfirstfree()`.
- Dependencies/integration: depends on mapped-kernel address helpers, `hub_data(nasid)->kern_vars`, and the global data area `GDA`.
- Risks/study notes: the replication policy is intentionally simplistic: node 0 always, optionally every online node. Comments explicitly note topology/headless-node limitations.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-memory.c`
- Purpose: NUMA memory discovery, node-distance computation, node-data placement, and memblock population for IP27.
- Key symbols: `__node_data[]`, `__node_distances[][]`, `compute_node_distance()`, `init_topology_matrix()`, `slot_psize_compute()`, `mlreset()`, `szmem()`, `node_mem_init()`, `prom_meminit()`, `arch_zone_limits_init()`.
- Dependencies/integration: consumes KL config board/router/memory-bank data, calls CPU/node probing and replication setup, programs Hub region/CALIAS settings, and publishes per-node `pglist_data`.
- Risks/study notes: several comments call out hacks and assumptions, especially around slot sizing and replicated text. `node_mem_init()` places node metadata directly at the first free PFN on that node rather than through a higher-level allocator.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-nmi.c`
- Purpose: cross-node NMI dump support that captures PROM-saved registers for each CPU and then resets the node.
- Key symbols: `install_cpu_nmi_handler()`, `nmi_cpu_eframe_save()`, `nmi_dump_hub_irq()`, `nmi_node_eframe_save()`, `nmi_eframes_save()`, `nmi_dump()`.
- Dependencies/integration: uses PROM-defined NMI memory areas (`NMI_ADDR`, `IP27_NMI_KREGS_OFFSET`), per-node Hub registers, and a spinlock to serialize the actual dump/reset path.
- Risks/study notes: `for (slice = 0; slice < NODE_NUM_CPUS(slice); slice++)` is worth checking if `NODE_NUM_CPUS` ever stops being a constant macro. The non-`REAL_NMI_SIGNAL` path waits until every online CPU reports in before resetting.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-reset.c`
- Purpose: restart/halt/poweroff hook installation for IP27.
- Key symbols: `ip27_machine_restart()`, `ip27_machine_halt()`, `ip27_machine_power_off()`, `ip27_reboot_setup()`.
- Dependencies/integration: uses Hub reset registers, PROM operation registers, and `smp_send_stop()` under `CONFIG_SMP`.
- Risks/study notes: poweroff is a stub that spins forever. Restart uses local reset instead of a richer firmware reboot path in the active build path.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-smp.c`
- Purpose: CPU discovery, IPI transport, secondary boot, and SMP ops definition for IP27.
- Key symbols: `node_scan_cpus()`, `cpu_node_probe()`, `intr_clear_all()`, `ip27_send_ipi_single()`, `ip27_boot_secondary()`, `ip27_smp_setup()`, `ip27_smp_ops`.
- Dependencies/integration: enumerates CPUs from KL config, sets `cputonasid`/`cputoslice`, boots secondaries with `LAUNCH_SLAVE`, and relies on earlier kernel-text replication.
- Risks/study notes: discovery uses KL `virtid` for `cpu_possible` but fills `cputonasid/cputoslice/sn_cpu_info` indexed by discovery order (`cpus_found`), so CPU-ID mapping is subtle and worth tracing through the generic MIPS SMP layer.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-timer.c`
- Purpose: HUB real-time counter support as both a clocksource and per-CPU clockevent on IP27.
- Key symbols: `rt_next_event()`, per-CPU `hub_rt_clockevent`, `hub_rt_counter_handler()`, `hub_rt_clocksource`, `hub_rt_clock_event_init()`, `hub_rt_clocksource_init()`, `hub_rtc_init()`, `plat_time_init()`.
- Dependencies/integration: programs Hub compare/pending registers, registers a 52-bit clocksource and sched_clock, and installs a per-CPU IRQ handler on `IP27_RT_TIMER_IRQ`.
- Risks/study notes: the clock rate is hardcoded through `NSEC_PER_CYCLE = 800`; comments admit this is a heuristic chosen from observed frequencies.

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-xtalk.c`
- Purpose: generic Crosstalk/XBow discovery for IP27 and bridge/w1 platform-device creation.
- Key symbols: `bridge_platform_create()`, `probe_one_port()`, `xbow_probe()`, `xtalk_probe_node()`, `xtalk_init()`.
- Dependencies/integration: reads Xtalk widget IDs from node SWIN windows, uses KL config to arbitrate XBow master ownership, and registers `"sgi_w1"` plus `"xtalk-bridge"` platform devices with resource/platform-data payloads.
- Risks/study notes: only Bridge/XBridge widgets get first-class handling; other widgets are just logged as unknown. Resource/address computation is heavily tied to NASID and SWIN layout macros.

## `sources/bpf-next/arch/mips/sgi-ip30/Makefile`
- Purpose: build manifest for SGI IP30 support.
- Key symbols/configuration: always builds IRQ/power/setup/timer/xtalk; console and SMP are config-gated.
- Dependencies/integration: reveals that IP30 timing and interrupt handling are HEART-based, while Crosstalk enumeration is separate.
- Risks/study notes: none beyond object selection.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-common.h`
- Purpose: shared constants and prototypes for IP30.
- Key symbols: `IP30_POWER_IRQ`, HEART interrupt numbers (`IP30_HEART_L0_IRQ` … `IP30_HEART_ERR_IRQ`), and declarations for IPI/SMP init.
- Dependencies/integration: included by the IRQ, setup, and SMP code to keep IRQ numbering consistent.
- Risks/study notes: header only.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-console.c`
- Purpose: early console output on IP30 via a fixed IOC3 UART mapping.
- Key symbols: `console_uart()`, `prom_putchar()`.
- Dependencies/integration: hardcodes IOC3 base `0x900000001f600000` and uses polled MMIO with `cpu_relax()`.
- Risks/study notes: unlike IP27, this path does not consult firmware/KL config; the console address is a fixed ABI assumption.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-irq.c`
- Purpose: HEART interrupt-controller implementation, including normal interrupt dispatch, fatal/error interrupt reporting, IRQ domain management, and affinity.
- Key symbols: `struct heart_irq_data`, `heart_irq_map`, per-CPU `irq_enable_mask`, `ip30_normal_irq()`, `ip30_error_irq()`, heart irq_chip methods, domain ops, `ip30_install_ipi()`, `arch_init_irq()`.
- Dependencies/integration: installs chained handlers on the HEART L0/L1/L2/error CPU lines, reserves hardware/software-specific interrupt bits, and uses the default Linux IRQ domain for device interrupts.
- Risks/study notes: `heart_domain_alloc()` allocates `struct heart_irq_data` but does not initialize `hd->cpu` or `hd->irq_mask`; the chip callbacks dereference both, so default-started IRQs would need careful tracing. Error IRQs panic after logging `HEART` state.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-power.c`
- Purpose: restart-hook installation for IP30.
- Key symbols: `ip30_machine_restart()`, `ip30_reboot_setup()`.
- Dependencies/integration: writes `HM_COLD_RST` into `heart_regs->mode` and installs `_machine_restart` at `subsys_initcall` time.
- Risks/study notes: this file only covers restart, not halt/poweroff. Several included headers are unused in the visible code, suggesting it may once have been broader.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-setup.c`
- Purpose: IP30 miscellaneous platform setup, especially memory visibility beyond the first PROM-reported 1GB and per-CPU timing init.
- Key symbols: global `heart_regs`, `ip30_mem_init()`, `ip30_cpu_time_init()`, `ip30_per_cpu_init()`, `plat_mem_setup()`.
- Dependencies/integration: reads HEART memory-bank config to free memory beyond PROM’s limited view, calibrates `mips_hpt_frequency` against HEART count, optionally registers SMP ops, and sets the I/O port base.
- Risks/study notes: the memory path uses `memblock_phys_free()` rather than explicit `memblock_add()`, so it assumes PROM already described the lower region correctly. `PROM_FLAG_DONT_FREE_TEMP` is required here to avoid an init hang per the comment.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-smp.c`
- Purpose: SMP bring-up for IP30 using firmware-populated `MPCONF` records and HEART L2 IPIs.
- Key symbols: `struct mpconf`, `ip30_smp_send_ipi_single()`, `ip30_smp_setup()`, `ip30_smp_boot_secondary()`, `ip30_smp_init_cpu()`, `ip30_smp_finish()`, `ip30_smp_ops`.
- Dependencies/integration: discovers CPUs by scanning fixed memory at `MPCONF_ADDR`, boots secondaries by writing launch/stack fields into those records, and uses HEART interrupt bits for reschedule and call-function IPIs.
- Risks/study notes: CPU numbering is nontrivial: `__cpu_number_map` / `__cpu_logical_map` are updated with a separate `ncpu` counter, so it is worth verifying how that interacts with generic SMP expectations. The code also hard-switches coherency mode for SMP.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-timer.c`
- Purpose: HEART-based clocksource plus CP0-compare clockevent setup for IP30.
- Key symbols: `ip30_heart_clocksource`, `ip30_heart_counter_read()`, `ip30_heart_clocksource_init()`, `plat_time_init()`.
- Dependencies/integration: uses the generic MIPS `c0_compare_interrupt` as the per-CPU clockevent and the HEART count register as the 52-bit continuous clocksource/sched_clock.
- Risks/study notes: although `ip30-common.h` defines a HEART timer IRQ, this file uses CP0 compare for events; HEART count is read-only timing infrastructure here.

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-xtalk.c`
- Purpose: basic Crosstalk/XBow scanning for IP30 and bridge/w1 platform-device registration.
- Key symbols: `bridge_platform_create()`, `xbow_widget_active()`, `xtalk_init_widget()`, `ip30_xtalk_init()`.
- Dependencies/integration: walks widget IDs in reverse so BaseIO is probed first, checks XBow link-alive bits, reads widget IDs through SWIN windows, and emits `"sgi_w1"` / `"xtalk-bridge"` platform devices.
- Risks/study notes: only Bridge/XBridge widgets are recognized. The reverse probe order is an intentional policy to stabilize device enumeration (`eth0` ordering).

## `sources/bpf-next/arch/mips/sgi-ip32/Makefile`
- Purpose: build manifest for SGI IP32/O2 support.
- Key symbols/configuration: always builds bus error, IRQ, platform, setup, reset, CRIME, memory, and DMA support.
- Dependencies/integration: shows CRIME/MACE support is split across common files plus platform-specific wiring.
- Risks/study notes: no config-gated console/SMP objects in this subset.

## `sources/bpf-next/arch/mips/sgi-ip32/crime.c`
- Purpose: early CRIME/MACE mapping and CRIME error-interrupt handlers.
- Key symbols: globals `crime`, `mace`, exported `mace`, `crime_init()`, `crime_memerr_intr()`, `crime_cpuerr_intr()`.
- Dependencies/integration: maps MACE I/O space and the CRIME/MACE register blocks, prints controller ID/revision, and services CRIME memory/CPU error interrupts requested by the IRQ code.
- Risks/study notes: memory errors can panic depending on status bits. `crime_init()` does not check `ioremap()` results in visible code.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-berr.c`
- Purpose: simple IP32 bus-error handler registration.
- Key symbols: `ip32_be_handler()`, `ip32_be_init()`.
- Dependencies/integration: installed through `board_be_init` from `ip32-setup.c`; on non-fixup faults it dumps registers/TLBs and then spins.
- Risks/study notes: this is intentionally minimal and largely fatal. There is no speculative/DMA error filtering as seen on IP28.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-common.h`
- Purpose: shared declarations for IP32 support files.
- Key symbols: init prototypes for CRIME, bus-error setup, poweroff preparation, and CRIME IRQ handlers.
- Dependencies/integration: ties together setup, IRQ, reset, memory, and platform registration.
- Risks/study notes: header only.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-dma.c`
- Purpose: platform DMA-address translation for the IP32 CRIME memory map.
- Key symbols: `phys_to_dma()`, `dma_to_phys()`, `RAM_OFFSET_MASK`.
- Dependencies/integration: implements the documented split where CPU, PCI, and non-PCI devices see different aliases of the same RAM.
- Risks/study notes: the code treats `dev == NULL` as “non-PCI device,” which is a subtle ABI contract callers must honor.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-irq.c`
- Purpose: full interrupt-controller glue for IP32, covering CRIME, MACE PCI, MACE ISA, and CPU interrupt dispatch.
- Key symbols: `crime_mask`, `macepci_mask`, `maceisa_mask`, multiple irq_chip instances, `ip32_irq0()`…`ip32_irq5()`, `plat_irq_dispatch()`, `arch_init_irq()`.
- Dependencies/integration: CRIME interrupt bit layout is the top-level demux; MACE ISA/PIC-style subinterrupts are further decoded from `mace->perif.ctrl.istat`. Error IRQs are bound to the handlers from `crime.c`.
- Risks/study notes: most dispatch paths service one source per trap using `__ffs()`. Unknown CPU interrupt lines fall into `ip32_unknown_interrupt()` and then spin forever after dumping state.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-memory.c`
- Purpose: memory-bank discovery for IP32 using CRIME bank-control registers.
- Key symbols: `prom_meminit()`.
- Dependencies/integration: calls `crime_init()` first, then iterates `crime->bank_ctrl[]`, translating banks above 256MB through `CRIME_HI_MEM_BASE`, and adds each bank to memblock.
- Risks/study notes: bank size is a coarse 32MB vs 128MB decision from a single control bit. The “bank != 0 && base == 0” rule means bank 0 is treated specially.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-platform.c`
- Purpose: platform-device registration for serial, Ethernet, audio, buttons, and RTC on IP32.
- Key symbols: `uart8250_device`, `meth_devinit()`, `sgio2audio_devinit()`, `sgio2btns_devinit()`, `ip32_rtc_device`, `sgio2_rtc_devinit()`.
- Dependencies/integration: serial ports are exposed as 8250 devices with padded register spacing, the RTC is configured with `ds1685_rtc_platform_data` including `plat_prepare_poweroff = ip32_prepare_poweroff`, and simple platform devices cover the rest.
- Risks/study notes: device creation is straightforward and mostly uses simple alloc/register patterns. The RTC `regstep = 0x100` is a key hardware quirk.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-reset.c`
- Purpose: restart/halt/poweroff and panic LED behavior for IP32.
- Key symbols: `ip32_poweroff()`, `ip32_machine_restart()`, `blink_timeout()`, `ip32_prepare_poweroff()`, `panic_event()`, `ip32_reboot_setup()`.
- Dependencies/integration: restart writes `CRIME_CONTROL_HARD_RESET`; poweroff dynamically looks up `ds1685_rtc_poweroff`; panic/blink state is driven via MACE LEDs and timers; hooks are installed at `subsys_initcall`.
- Risks/study notes: if the RTC poweroff symbol cannot be found or loaded, the machine spins forever. Shutdown state is tracked in unsynchronized globals.

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-setup.c`
- Purpose: IP32 basic setup, bus-error hook registration, timer calibration, optional MAC import from firmware, and serial-console selection.
- Key symbols: `plat_time_init()`, `plat_mem_setup()`, helper `str2hexnum()` / `str2eaddr()` under `CONFIG_SGI_O2MACE_ETH`.
- Dependencies/integration: calibrates `mips_hpt_frequency` by comparing CP0 count with the CRIME master timer, sets `board_be_init = ip32_be_init`, optionally copies `ArcGetEnvironmentVariable("eaddr")` into `o2meth_eaddr`, and selects `ttyS` consoles from ARCS vars.
- Risks/study notes: the MAC parser assumes a valid firmware `eaddr` string and does not visibly check for `NULL`. Timer calibration uses a fixed 10ms wait window.

## `sources/bpf-next/arch/mips/sibyte/Kconfig`
- Purpose: configuration matrix for SiByte SB1/BCM112x/BCM1480-class SoCs, console choice, bus watcher, profiling, and stepping-specific CPU feature selection.
- Key symbols/configuration: SoC family bools (`SIBYTE_SB1250`, `SIBYTE_BCM1x80`, etc.), stepping choice (`CPU_SB1_PASS_*`), `SIBYTE_CFE_CONSOLE`, `SIBYTE_BUS_WATCHER`, `SIBYTE_BW_TRACE`, `SIBYTE_TBPROF`.
- Dependencies/integration: selects timer/clocksource, firmware, IRQ, SMP, and profiling capabilities consumed by the platform code.
- Risks/study notes: stepping selection materially changes enabled CPU features (`CPU_HAS_PREFETCH`, pass-2 handling), so it is not cosmetic.

## `sources/bpf-next/arch/mips/sibyte/Makefile`
- Purpose: top-level build wiring for SiByte SoC families and associated board/common code.
- Key symbols/configuration: pulls in `sb1250/`, `bcm1480/`, `common/`, and optionally `swarm/` based on SoC/board config.
- Dependencies/integration: separates SoC-common logic from board-specific platform layers.
- Risks/study notes: none; this is a clean dependency map.

## `sources/bpf-next/arch/mips/sibyte/bcm1480/Makefile`
- Purpose: build manifest for BCM1480-family SoC support.
- Key symbols/configuration: always builds `setup.o irq.o time.o`; `smp.o` depends on `CONFIG_SMP`.
- Dependencies/integration: indicates setup/IRQ/time are the always-on core, with SMP layered on top.
- Risks/study notes: none.

## `sources/bpf-next/arch/mips/sibyte/bcm1480/irq.c`
- Purpose: BCM1480 interrupt-controller implementation with IMR masking, affinity, HT/LDT acking, mailbox/IPI support, and CPU interrupt dispatch.
- Key symbols: `bcm1480_irq_owner[]`, `bcm1480_mask_irq()`, `bcm1480_unmask_irq()`, `bcm1480_set_affinity()`, `ack_bcm1480_irq()`, `bcm1480_irq_type`, `init_bcm1480_irqs()`, `arch_init_irq()`, `dispatch_ip2()`, `plat_irq_dispatch()`.
- Dependencies/integration: programs per-CPU IMR map/mask registers, maps most interrupts to IP2, mailboxes to IP3, timers to IP4, and integrates with SMP mailbox handling from `smp.c`.
- Risks/study notes: `dispatch_ip2()` has asymmetric logic between high and low halves and only visibly checks `mask_l` when `mask_h == 1`; low-half delivery behavior is worth verifying carefully. Affinity moves ownership between physical CPUs by rewriting IMRs under a raw spinlock.

## `sources/bpf-next/arch/mips/sibyte/bcm1480/setup.c`
- Purpose: BCM1480/BCM1x80 revision decoding and platform identification.
- Key symbols: exported `soc_type`, exported `periph_rev`, exported `zbbus_mhz`, globals `sb1_pass`, `soc_pass`, `part_type`, `soc_str`, `pass_str`, `bcm1480_setup()`.
- Dependencies/integration: reads SB1 PRID plus SoC revision/config registers, decodes known parts/revisions, computes ZBbus speed from PLL-divisor fields, and prints a board summary.
- Risks/study notes: unknown revisions fall back to generic strings or trigger restart. The revision tables are explicit and incomplete by construction.

## `sources/bpf-next/arch/mips/sibyte/bcm1480/smp.c`
- Purpose: BCM1480 SMP support built around firmware CPU start/stop and mailbox IPIs.
- Key symbols: mailbox register arrays, `bcm1480_smp_init()`, `bcm1480_send_ipi_single()`, `bcm1480_boot_secondary()`, `bcm1480_smp_setup()`, `bcm1480_smp_ops`, `bcm1480_mailbox_interrupt()`.
- Dependencies/integration: uses CFE (`cfe_cpu_start`, `cfe_cpu_stop`) for CPU lifecycle, programs mailbox registers directly for IPIs, and hands clockevent bring-up to `sb1480_clockevent_init()`.
- Risks/study notes: physical vs logical CPU numbering is mediated by `cpu_logical_map()` and the firmware stop/start API, so CPU-map assumptions should be checked with the generic MIPS SMP layer. Mailbox actions are packed into the upper 16 bits.

## `sources/bpf-next/arch/mips/sibyte/bcm1480/time.c`
- Purpose: BCM1480 platform time init wrapper.
- Key symbols: `plat_time_init()`.
- Dependencies/integration: simply invokes `sb1480_clocksource_init()` and `sb1480_clockevent_init()`.
- Risks/study notes: all real timing logic lives outside this file; this is a thin integration point.

## `sources/bpf-next/arch/mips/sibyte/common/Makefile`
- Purpose: build manifest for SiByte common firmware/utility support.
- Key symbols/configuration: `cfe.o` always; `dma.o`, `bus_watcher.o`, `cfe_console.o`, `sb_tbprof.o` are config-gated.
- Dependencies/integration: groups firmware entry, optional SWIOTLB, optional bus-watcher diagnostics, and optional firmware-console support.
- Risks/study notes: none.

## `sources/bpf-next/arch/mips/sibyte/common/bus_watcher.c`
- Purpose: interrupt-driven monitoring and aggregation of SiByte bus/L2/memory error counters, with optional `/proc/bus_watcher` reporting and optional trace-buffer capture.
- Key symbols: `struct bw_stats_struct bw_stats`, `check_bus_watcher()`, `bw_proc_show()`, `sibyte_bw_int()`, `sibyte_bus_watcher()`.
- Dependencies/integration: reads SoC-specific SCD bus-watcher registers, requests `K_INT_BAD_ECC`, `K_INT_COR_ECC`, and `K_INT_IO_BUS`, optionally publishes procfs output, and may control the trace engine under `CONFIG_SIBYTE_BW_TRACE`.
- Risks/study notes: stats are global and updated from IRQ context without locking against procfs reads. The interrupt handler destructively reads and clears hardware status, so later diagnostics depend on the cached software snapshot.

## `sources/bpf-next/arch/mips/sibyte/common/cfe.c`
- Purpose: main CFE firmware integration layer: boot ABI decoding, command-line import, memory enumeration, reboot/halt hooks, optional initrd handling, console handle setup, and SMP-op registration.
- Key symbols: `cfe_cons_handle`, `cfe_linux_exit()`, `cfe_linux_restart()`, `cfe_linux_halt()`, `prom_meminit()`, `initrd_setup()`, `prom_init()`, `prom_putchar()`.
- Dependencies/integration: parses several bootloader/CFE argument layouts, initializes the CFE API, reads `LINUX_CMDLINE`, enumerates RAM through `cfe_enummem()`, reserves initrd, and registers either `sb_smp_ops` or `bcm1480_smp_ops`.
- Risks/study notes: early failure paths spin forever because normal panic/reporting is not yet reliable. Memory enumeration intentionally trims 512 bytes from each region for prefetch safety, which is an implementation detail worth noticing.

## `sources/bpf-next/arch/mips/sibyte/common/cfe_console.c`
- Purpose: Linux console backend that writes through CFE firmware.
- Key symbols: `cfe_console_write()`, `cfe_console_setup()`, `sb1250_cfe_cons`, `sb1250_cfe_console_init()`.
- Dependencies/integration: uses `cfe_write()` on the global `cfe_cons_handle`, optionally inspects firmware `BOOT_CONSOLE`, and registers at `console_initcall`.
- Risks/study notes: negative `cfe_write()` results are effectively ignored by the loop bodies, so firmware write failures are not handled robustly. The setup path is conservative and may reject the console if the compiled console mix does not match firmware naming.

## `sources/bpf-next/arch/mips/sibyte/common/dma.c`
- Purpose: platform SWIOTLB initialization hook for SiByte systems.
- Key symbols: `plat_swiotlb_setup()`.
- Dependencies/integration: unconditionally calls `swiotlb_init(true, SWIOTLB_VERBOSE)` when `CONFIG_SWIOTLB` includes this object.
- Risks/study notes: simple and global; there is no sizing/tuning logic in this file.
