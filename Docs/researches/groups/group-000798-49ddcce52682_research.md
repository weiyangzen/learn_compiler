## `sources/bpf-next/arch/mips/sibyte/common/sb_tbprof.c`
- Purpose/integration: char device driver `sb_tbprof` (major 240) for SiByte ZBbus trace-buffer profiling. It allocates a large vmalloc trace buffer, arms SCD perf counters/trace hardware, exposes `read()` plus ioctls `SBPROF_ZBSTART`, `SBPROF_ZBSTOP`, `SBPROF_ZBWAITFULL`, and registers `/dev/tb` via a class/device.
- Key symbols/deps: global `sbp` state (`open`, waitqueues, mutex, `sbprof_tbbuf`, `tb_enable`, `tb_armed`), inline MIPS asm helpers `zclk_timer_init`/`zclk_get`, IRQ handlers `sbprof_tb_intr` and `sbprof_pc_intr`, SoC-specific interrupt/register macros from `sb1250_*` or `bcm1480_*`, and exported `zbbus_mhz` for `tb_period`.
- Risks/study notes: visible lifecycle bugs/races are important here. `sbprof_tb_release()` rejects release unless `sbp.open == SB_CLOSED`, which contradicts normal open-state teardown. `sbprof_zbprof_stop()` waits for `!tb_armed` before clearing `tb_enable`, while the trace IRQ clears `tb_armed` on shutdown only when `tb_enable` is already false, matching the in-code race comment and suggesting a hang-prone stop path.

## `sources/bpf-next/arch/mips/sibyte/sb1250/Makefile`
- Purpose/integration: builds the common SB1250 platform objects `setup.o irq.o time.o`, with `smp.o` added only under `CONFIG_SMP`.
- Key symbols/deps: no logic here; it defines the minimum platform bring-up set and shows SMP support is optional and split cleanly into its own TU.
- Study notes: useful as the entry point for which files participate in SB1250 board support.

## `sources/bpf-next/arch/mips/sibyte/sb1250/irq.c`
- Purpose/integration: low-level interrupt-controller support for SB1250 IMR hardware. It sets IRQ chip ops, CPU affinity handling, interrupt mapping/masking, and platform dispatch from CP0 pending bits into Linux IRQ numbers.
- Key symbols/deps: `sb1250_irq_owner[]` tracks physical CPU ownership; `sb1250_mask_irq()`/`sb1250_unmask_irq()` serialize IMR updates with `sb1250_imr_lock`; `sb1250_set_affinity()` migrates an interrupt between CPUs; `arch_init_irq()` programs IMR routing and mailbox exceptions; `plat_irq_dispatch()` handles CPU timer/perf/mailbox/IP2 cascades.
- Risks/study notes: LDT handling in `ack_sb1250_irq()` clears status on all CPUs and emits EOI, so review it together with any HT/LDT bridge setup. Dispatch uses `fls64(mask) - 1`, so highest pending IMR bit wins.

## `sources/bpf-next/arch/mips/sibyte/sb1250/setup.c`
- Purpose/integration: decodes SiByte SoC revision data, exports global SoC identity/clock info, and enforces stepping-specific workaround configuration at early boot.
- Key symbols/deps: globals `soc_type`, `soc_pass`, `periph_rev`, `zbbus_mhz`; helpers `setup_bcm1250()`, `setup_bcm112x()`, `sys_rev_decode()`, `sb1250_m3_workaround_needed()`; `sb1250_setup()` reads `A_SCD_SYSTEM_REVISION` and `A_SCD_SYSTEM_CFG`, computes bus MHz from PLL divider, and may `machine_restart(NULL)` on unknown or unsafe combinations.
- Risks/study notes: this file hard-fails boot for unrecognized revisions or missing workaround configs, so it is part policy gate, not just reporting. `zbbus_mhz` is consumed elsewhere, including profiling code.

## `sources/bpf-next/arch/mips/sibyte/sb1250/smp.c`
- Purpose/integration: SMP bring-up and IPI/mailbox support for SB1250 using CFE firmware services and IMR mailbox registers.
- Key symbols/deps: mailbox register arrays, `sb1250_send_ipi_single()`/`sb1250_send_ipi_mask()`, `sb1250_boot_secondary()` via `cfe_cpu_start()`, `sb1250_smp_setup()` via `cfe_cpu_stop()` to discover secondaries, `sb_smp_ops`, and `sb1250_mailbox_interrupt()` decoding `SMP_RESCHEDULE_YOURSELF` / `SMP_CALL_FUNCTION`.
- Risks/study notes: CPU mapping is explicit via `__cpu_number_map`/`__cpu_logical_map`; comments note assumptions around physical CPU 0 as boot CPU. Mailbox payload lives in upper 16 bits of the register.

## `sources/bpf-next/arch/mips/sibyte/sb1250/time.c`
- Purpose/integration: platform time-init wrapper for SB1250.
- Key symbols/deps: `plat_time_init()` simply calls external `sb1250_clocksource_init()` and `sb1250_clockevent_init()`.
- Study notes: timing implementation is intentionally split elsewhere; this file is just the MIPS platform hook.

## `sources/bpf-next/arch/mips/sibyte/swarm/Makefile`
- Purpose/integration: builds SWARM/LittleSur platform files: core setup/platform glue plus two legacy RTC implementations, with `swarm-i2c.o` gated by `CONFIG_I2C_BOARDINFO`.
- Key symbols/deps: indicates both direct RTC access code and I2C board-info registration coexist in this platform subtree.
- Study notes: useful for seeing that RTC support is partly legacy board code rather than fully DT-driven.

## `sources/bpf-next/arch/mips/sibyte/swarm/platform.c`
- Purpose/integration: registers non-DT platform devices for SWARM-class SiByte boards: optional GenBus PATA and built-in MAC instances.
- Key symbols/deps: SWARM PATA resources/`pata_platform_info`, `swarm_pata_init()` reading GenBus mapping registers to determine whether IDE is enabled, macro-generated `sb1250-mac` devices 0..3, and `sb1250_device_init()` selecting device count from exported `soc_type`.
- Risks/study notes: PATA registration depends on runtime hardware decode registers and rejects mappings outside the GenBus physical window. MAC count selection is purely SoC-type based here.

## `sources/bpf-next/arch/mips/sibyte/swarm/rtc_m41t81.c`
- Purpose/integration: bit-banged-through-SMBus RTC accessors for ST M41T81, used by SWARM persistent-clock hooks.
- Key symbols/deps: raw SMBus transactions in `m41t81_read()`/`m41t81_write()` against controller 1 registers, time conversion helpers `m41t81_set_time()`/`m41t81_get_time()`, and `m41t81_probe()`.
- Risks/study notes: write path does not propagate per-register write failures; `m41t81_set_time()` always returns 0. Time handling ignores century and assumes years are >= 2000.

## `sources/bpf-next/arch/mips/sibyte/swarm/rtc_xicor1241.c`
- Purpose/integration: SMBus RTC/NVRAM accessors for Xicor X1241, alternative SWARM persistent-clock backend.
- Key symbols/deps: three-byte address/data protocol in `xicor_read()`/`xicor_write()`, RTC unlock sequence through `X1241REG_SR_WEL`/`RWEL`, time getters/setters, and `xicor_probe()`.
- Risks/study notes: year is split across `YR` and `Y2K`; hour handling preserves 12h vs 24h format. As with the M41T81 driver, most write helpers do not bubble errors up to callers.

## `sources/bpf-next/arch/mips/sibyte/swarm/setup.c`
- Purpose/integration: SWARM board-level early setup, board type string, bus-error handler, and persistent-clock glue over the two legacy RTC drivers.
- Key symbols/deps: `get_system_type()`, `swarm_be_handler()`, `swarm_rtc_type`, `read_persistent_clock64()`/`update_persistent_clock64()`, `plat_mem_setup()` selecting `bcm1480_setup()` or `sb1250_setup()`, probing both RTCs, and optional VGA console registration.
- Risks/study notes: RTC probe order means `m41t81_probe()` overwrites a prior Xicor match if both succeed. `update_persistent_clock64()` returns `-1` for no RTC rather than a standard errno.

## `sources/bpf-next/arch/mips/sibyte/swarm/swarm-i2c.c`
- Purpose/integration: static I2C board-info registration for an `m41t81` on bus 1 at address `0x68`.
- Key symbols/deps: `swarm_i2c_info1[]`, `i2c_register_board_info()`, and `arch_initcall(swarm_i2c_init)`.
- Study notes: this is additive to the legacy direct-access RTC code; it exists only when `CONFIG_I2C_BOARDINFO` is enabled.

## `sources/bpf-next/arch/mips/sni/Makefile`
- Purpose/integration: collects SNI platform support files for IRQ, reset, setup, several board families, and time; `eisa.o` is conditional on `CONFIG_EISA`.
- Key symbols/deps: shows board-family split across `a20r`, `rm200`, `pcimt`, and `pcit`.
- Study notes: use this to locate which translation units matter for a given SNI board type.

## `sources/bpf-next/arch/mips/sni/a20r.c`
- Purpose/integration: A20R/Tower/Minitower-specific device registration plus interrupt-controller logic for the OASIC-style SNI boards.
- Key symbols/deps: platform devices for serial8250, DS1216 RTC, Intel 82596 NIC, NCR53c710 SCSI, and SC26xx serial; `a20r_update_cause_ip()` assembly sequence to refresh CAUSE IP bits; `a20r_irq_type`, `a20r_hwint()`, `sni_a20r_irq_init()`, and `snirm_a20r_setup_devinit()`.
- Risks/study notes: interrupt delivery relies on chipset-specific status-refresh side effects from `a20r_update_cause_ip()`. Device registration is gated on `sni_brd_type`.

## `sources/bpf-next/arch/mips/sni/eisa.c`
- Purpose/integration: minimal virtual EISA root device used when no dedicated EISA bridge driver exists.
- Key symbols/deps: `eisa_root_dev`, `eisa_bus_root`, and `sni_eisa_root_init()` registering the platform device then calling `eisa_root_register()`.
- Risks/study notes: the success check in `sni_eisa_root_init()` appears inverted: `if (!r) return r;` returns immediately on successful `platform_device_register()`, so the rest of setup is skipped. That looks like a real logic bug in the visible code.

## `sources/bpf-next/arch/mips/sni/irq.c`
- Purpose/integration: top-level SNI IRQ dispatch glue plus generic ISA PIC cascade handling.
- Key symbols/deps: global function pointer `sni_hwint`, `plat_irq_dispatch()` delegating all platform dispatch, `sni_isa_irq_handler()` via `i8259_irq()`, and `arch_init_irq()` selecting board-specific init by `sni_brd_type`.
- Study notes: the real interrupt hierarchy is split into board files; this file is the platform switchboard.

## `sources/bpf-next/arch/mips/sni/pcimt.c`
- Purpose/integration: RM300/RM200-Cxx PCI MiniTower/Desktop support: board detection, second-level cache handling, PCI resources/controller, interrupt controller, and basic devices.
- Key symbols/deps: `sni_pcimt_sc_init()`, `sni_pcimt_detect()`, platform devices for serial8250 and `rtc_cmos`, resource reservations, `sni_controller` under `CONFIG_PCI`, `pcimt_irq_type`, `pcimt_hwint1()/hwint3()`, `sni_pcimt_irq_init()`, `sni_pcimt_init()`, and `snirm_pcimt_setup_devinit()`.
- Risks/study notes: comments document broken ASIC PCI interrupt acknowledge behavior, so ISA IRQs deliberately use `i8259_irq()` instead of hardware INT-ACK. `pcimt_hwint0()` is intentionally unimplemented and panics.

## `sources/bpf-next/arch/mips/sni/pcit.c`
- Purpose/integration: PCI Tower / CPlus board support: resource reservation, PCI controller, interrupt controller, and basic platform devices.
- Key symbols/deps: serial and CMOS devices, `pcit_pcspeaker_pdev`, `sni_pcit_controller`, `pcit_irq_type`, `pcit_hwint0()/hwint1()`, `sni_pcit_irq_init()`, `sni_pcit_cplus_irq_init()`, `sni_pcit_init()`, and device-init registration based on `sni_brd_type`.
- Study notes: CPlus and non-CPlus variants differ mainly in serial layout and CP0 interrupt routing.

## `sources/bpf-next/arch/mips/sni/reset.c`
- Purpose/integration: reboot/poweroff implementation for SNI machines.
- Key symbols/deps: `kb_wait()`, `sni_machine_restart()` repeatedly pulsing keyboard-controller port `0x64` with `0xfe`, and `sni_machine_power_off()` writing `PCIMT_CSWCSM`.
- Risks/study notes: restart is an infinite retry loop with local IRQs disabled; fallback behavior is effectively “keep trying forever”.

## `sources/bpf-next/arch/mips/sni/rm200.c`
- Purpose/integration: RM200-specific device registration and a custom memory-mapped dual-8259 plus board interrupt-controller implementation.
- Key symbols/deps: platform devices for serial, DS1216, NIC, SCSI; in-memory PIC accessors `rm200_pic_master/slave`; `sni_rm200_i8259A_chip` with custom mask/ack and spurious detection; `sni_rm200_i8259_irqs()`, board IRQ chip `rm200_irq_type`, `sni_rm200_hwint()`, and `sni_rm200_irq_init()`.
- Risks/study notes: this file reimplements 8259 logic because the PIC is not port-I/O accessible. It uses separate IRQ spaces: onboard ISA PIC IRQs are based at 32, while board interrupts are 24..28.

## `sources/bpf-next/arch/mips/sni/setup.c`
- Purpose/integration: early SNI platform selection/setup, console/display setup, reboot hooks, and PCI quirks.
- Key symbols/deps: exported `sni_brd_type`, `plat_mem_setup()` reading IDPROM board/cpu type, setting `system_type`, dispatching to `sni_a20r_init()` / `sni_pcit_init()` / `sni_rm200_init()` / `sni_pcimt_init()`, and wiring `_machine_restart` / `pm_power_off`.
- Risks/study notes: console selection under non-ARC firmware parses PROM env vars and distinguishes `ttyS` vs `ttySC`. The Cirrus PCI fixups patch VGA registers because firmware leaves RAM-size state wrong.

## `sources/bpf-next/arch/mips/sni/time.c`
- Purpose/integration: SNI timer calibration and A20R periodic clockevent support.
- Key symbols/deps: A20R dual-counter programming in `a20r_set_periodic()`, `a20r_clockevent_device`, `a20r_interrupt()`, generic 8254 sampling via `dosample()` to compute `mips_hpt_frequency`, and `plat_time_init()` choosing A20R timer setup for specific boards before `setup_pit_timer()`.
- Risks/study notes: this code calibrates CPU count frequency by polling PIT channel 0 rather than using PIT interrupts, because comments say interrupt-driven use is buggy.

## `sources/bpf-next/arch/mips/tools/Makefile`
- Purpose/integration: declares MIPS host tools `elf-entry` and `loongson3-llsc-check`.
- Key symbols/deps: `hostprogs`, phony targets wrapping built binaries.
- Study notes: these are build-time utilities, not target-side code.

## `sources/bpf-next/arch/mips/tools/elf-entry.c`
- Purpose/integration: host utility printing the canonical entry address of a 32-bit or 64-bit ELF file.
- Key symbols/deps: endian helpers, ELF header union, class/data dispatch in `main()`, and sign-extension of 32-bit `e_entry` to a canonical 64-bit printed value.
- Risks/study notes: it reads a full `sizeof(union)` header up front and uses text-mode `fopen("r")`; that is fine on normal Unix build hosts but not maximally portable.

## `sources/bpf-next/arch/mips/tools/generic-board-config.sh`
- Purpose/integration: shell helper to merge generic-board config fragments into a kernel config only when each fragment’s `# require ...` predicates are satisfied.
- Key symbols/deps: arguments `srctree objtree ref_cfg cfg boards_origin`, `print_skipped` behavior based on origin, `grep/cut/while read` requirement parser, and final call to `scripts/kconfig/merge_config.sh`.
- Risks/study notes: requirement handling explicitly understands only `=y` and `=n`. It treats config lines as regexes inside `grep -E`, which is acceptable for normal `CONFIG_*` names but worth remembering.

## `sources/bpf-next/arch/mips/tools/loongson3-llsc-check.c`
- Purpose/integration: host-side static verifier for Loongson 3 LL/SC loops in `vmlinux`, enforcing sync-before-LL and safe branch targets.
- Key symbols/deps: instruction classifiers `is_ll`, `is_sc`, `is_sync`, `is_branch`; loop checker `check_ll()`; section scanner `check_code()`; ELF mmap/section walk in `main()`.
- Risks/study notes: it only accepts little-endian 64-bit ELF images. Branches that leave an LL/SC loop must land on a `sync`, preventing speculative accesses outside the intended retry loop.

## `sources/bpf-next/arch/mips/txx9/Kconfig`
- Purpose/integration: defines TXx9 machine/SoC configuration graph for MIPS, including common machine capabilities and Toshiba board options.
- Key symbols/deps: `MACH_TX49XX`, `MACH_TXX9`, `TOSHIBA_RBTX4927`, SoC booleans `SOC_TX4927`/`SOC_TX4938`, backplane options `TOSHIBA_FPCIB0` and `PICMG_PCI_BACKPLANE_DEFAULT`, and placeholder `PCI_TX4927`.
- Study notes: most platform capability selection is encoded here rather than in C; it determines clockevent, PCI, IRQ, GPIO, and endianness support.

## `sources/bpf-next/arch/mips/txx9/Makefile`
- Purpose/integration: top-level build routing for TXx9 common code and Toshiba board code.
- Key symbols/deps: `generic/` is built for `CONFIG_MACH_TX49XX`; `rbtx4927/` is built for `CONFIG_TOSHIBA_RBTX4927`.
- Study notes: board code layers on top of generic SoC support.

## `sources/bpf-next/arch/mips/txx9/generic/Makefile`
- Purpose/integration: builds shared TXx9 platform code plus SoC-specific setup/IRQ files and optional Super I/O support.
- Key symbols/deps: `setup.o` always, `pci.o` under `CONFIG_PCI`, `mem_tx4927.o` shared by both TX4927/TX4938, and `smsc_fdc37m81x.o` for FPCIB0.
- Study notes: the split shows which facilities are common versus per-SoC.

## `sources/bpf-next/arch/mips/txx9/generic/irq_tx4927.c`
- Purpose/integration: initializes TX4927 interrupt controller and raises priority of key classes.
- Key symbols/deps: `mips_cpu_irq_init()`, `txx9_irq_init()`, chained handler on `MIPS_CPU_IRQ_BASE + TX4927_IRC_INT`, and priority boosts for ECC/WTO/PCI errors, timers, and SIO.
- Study notes: the chained IRQ model means the CPU sees one cascade and `txx9_irq()` handles the second level.

## `sources/bpf-next/arch/mips/txx9/generic/irq_tx4938.c`
- Purpose/integration: TX4938 analogue of the TX4927 IRQ init file.
- Key symbols/deps: same structure as TX4927 but using `TX4938_*` constants and counts.
- Study notes: mostly parallel code; differences are SoC constant sets rather than logic.

## `sources/bpf-next/arch/mips/txx9/generic/mem_tx4927.c`
- Purpose/integration: derives total RAM size from TX4927 SDRAM controller configuration registers.
- Key symbols/deps: `tx4927_process_sdccr()` decoding enable/bank/row/column/width fields from a 64-bit SDRAMC config register, and `tx4927_get_mem_size()` summing all channels.
- Risks/study notes: comments admit magic bit decoding lacks named masks. This file is foundational for early memory sizing on boards using PROM-initialized SDRAM.

## `sources/bpf-next/arch/mips/txx9/generic/pci.c`
- Purpose/integration: shared TXx9 PCI support: early 66MHz capability scan, PCI resource/controller allocation, platform PCI init, boot-arg parsing, and fixups/quirks.
- Key symbols/deps: `txx9_pci66_check()`, `txx9_primary_pcic`, `txx9_alloc_pci_controller()`, `txx9_arch_pci_init()`, global options `txx9_pci_option` / `txx9_pci_err_action`, SMSC/i8259 bridge helpers under `CONFIG_TOSHIBA_FPCIB0`, `tc35815_fixup()`, `final_fixup()`, `pcibios_map_irq()`, and `txx9_pcibios_setup()`.
- Risks/study notes: resource auto-allocation halves requested windows until something fits. `pcibios_map_irq()` depends on function pointer `txx9_pci_map_irq`; the visible code sets it inside `txx9_pcibios_setup()`, so initialization order is worth tracing when studying PCI bring-up.

## `sources/bpf-next/arch/mips/txx9/generic/setup.c`
- Purpose/integration: central TXx9 platform framework: board discovery, command-line preprocessing, early cache tweaks, fallback halt/reset, platform wrappers, clock registration, and a large set of shared device-registration helpers.
- Key symbols/deps: global board vector `txx9_board_vec`, `prom_init_cmdline()`, `preprocess_cmdline()`, `select_board()`, `prom_init()`, `plat_mem_setup()`, `arch_init_irq()`, `plat_time_init()`, `plat_irq_dispatch()`, plus helpers for watchdog, SPI, MAC, serial, physmap flash, NAND, GPIO LEDs, DMAC, and SRAM sysfs export.
- Risks/study notes: this file is the real integration hub. It rewrites `arcs_cmdline` by consuming TXx9-specific parameters (`board=`, `masterclk=`, `icdisable`, `dcdisable`, `toeon/off`) and then forwards the remainder.

## `sources/bpf-next/arch/mips/txx9/generic/setup_tx4927.c`
- Purpose/integration: TX4927 SoC setup: watchdog/reset, bus-error reporting, clock derivation, SDRAM/EBUS resource publication, timer/PIO init, and shared peripheral wrappers.
- Key symbols/deps: `tx4927_wdr_init()`, `tx4927_machine_restart()`, `tx4927_be_handler()`, `tx4927_setup()`, `tx4927_time_init()`, `tx4927_sio_init()`, `tx4927_mtd_init()`, `tx4927_dmac_init()`, `tx4927_aclc_init()`, and late `tx4927_stop_unused_modules()`.
- Risks/study notes: clock calculations depend on `CCFG_DIVMODE`; if `txx9_master_clock` is absent the code assumes a default CPU clock of 200MHz. Restart is watchdog-based with an external-then-internal fallback path.

## `sources/bpf-next/arch/mips/txx9/generic/setup_tx4938.c`
- Purpose/integration: TX4938/TX4937 SoC setup parallel to TX4927, with extra handling for SRAM, SPI, ATA, NAND, Ethernet, dual DMA controllers, and module clock gating.
- Key symbols/deps: `tx4938_setup()`, `tx4938_machine_restart()`, `tx4938_be_handler()`, `tx4938_time_init()`, `tx4938_sio_init()`, `tx4938_spi_init()`, `tx4938_ethaddr_init()`, `tx4938_ata_init()`, `tx4938_ndfmc_init()`, `tx4938_dmac_init()`, `tx4938_sramc_init()`, and late `tx4938_stop_unused_modules()`.
- Risks/study notes: feature availability is controlled heavily by `pcfg` bits. On pure TX4938, PCIC1/ETH0/ETH1 clocks/resets are toggled explicitly based on pinmux/function selection.

## `sources/bpf-next/arch/mips/txx9/generic/smsc_fdc37m81x.c`
- Purpose/integration: helper library for configuring the SMSC FDC37M81x Super I/O chip through its config-index/data ports.
- Key symbols/deps: global base `g_smsc_fdc37m81x_base`, raw accessors `smsc_fdc37m81x_rd()` / `smsc_dc37m81x_wr()`, public config begin/end/get/set functions, and `smsc_fdc37m81x_init()` chip-ID probe.
- Risks/study notes: it stores only one global base and warns if reinitialized. Under `DEBUG` it can dump common and keyboard logical-device registers.

## `sources/bpf-next/arch/mips/txx9/rbtx4927/Makefile`
- Purpose/integration: builds the Toshiba RBTX4927 board support trio `prom.o setup.o irq.o`.
- Study notes: small board layer; most reusable logic is in `generic/`.

## `sources/bpf-next/arch/mips/txx9/rbtx4927/irq.c`
- Purpose/integration: board-specific interrupt nesting for RBTX4927/RBTX4937, especially the IOC sub-controller hanging off TXx9 IRQ space.
- Key symbols/deps: `toshiba_rbtx4927_irq_nested()` reading IOC status, IOC mask/unmask chip ops, `toshiba_rbtx4927_irq_ioc_init()`, `rbtx4927_irq_dispatch()` bridging CP0 pending bits to either CPU IRQs or `txx9_irq()`, and `rbtx4927_irq_setup()`.
- Study notes: IOC interrupts are a third level below the CPU and TXx9 cascade. Ethernet IRQ polarity is forced high-active here.

## `sources/bpf-next/arch/mips/txx9/rbtx4927/prom.c`
- Purpose/integration: board PROM hook for memory registration and early serial output.
- Key symbols/deps: `rbtx4927_prom_init()` adds RAM via `memblock_add(0, tx4927_get_mem_size())` and initializes early putchar on SIO0.
- Study notes: this is extremely early init; it depends on memory sizing from generic TX4927 SDRAM decode.

## `sources/bpf-next/arch/mips/txx9/rbtx4927/setup.c`
- Purpose/integration: board-level setup for RBTX4927 and RBTX4937: clock assumptions, PCI reset/config, GPIO, restart, time, RTC/NIC/flash/DMAC/ACLC/LED device registration, and board vectors.
- Key symbols/deps: `tx4927_pci_setup()` / `tx4937_pci_setup()`, `rbtx4927_gpio_init()`, `rbtx4927_mem_setup()`, `rbtx4927_clock_init()` / `rbtx4937_clock_init()`, `rbtx4927_time_init()`, `rbtx4927_device_init()`, and exported board vectors `rbtx4927_vec` / `rbtx4937_vec`.
- Risks/study notes: PCI clock mode may be re-evaluated after a 66MHz capability scan, causing a full bus/PCIC reset and reinit. Board code assumes PROM preconfigured EBUS/SDRAM and encoded PCI divider straps.

## `sources/bpf-next/arch/mips/vdso/Kconfig`
- Purpose/integration: disables MIPS VDSO when building for microMIPS.
- Key symbols/deps: `MIPS_DISABLE_VDSO` defaults true when `CPU_MICROMIPS`.
- Study notes: rationale is explicit in the comment: GCC can emit GOT-using calls that are unusable in this relocation-free VDSO.

## `sources/bpf-next/arch/mips/vdso/Makefile`
- Purpose/integration: full MIPS VDSO build recipe for native, O32, and N32 ABIs, including raw `.so` generation, validation, and conversion into C image blobs.
- Key symbols/deps: `obj-vdso-y`, `ccflags-vdso`/`cflags-vdso`, multi-ABI object rules, `cmd_vdso_mips_check` rejecting PIC `jalr t9`, `genvdso` hostprog, and `CONFIG_MIPS_DISABLE_VDSO` filtering out `vgettimeofday.o`.
- Risks/study notes: the build is intentionally strict: no jump tables, no stack protector, explicit-relocs if available, and post-link disassembly checks for unsupported call sequences.

## `sources/bpf-next/arch/mips/vdso/config-n32-o32-env.c`
- Purpose/integration: pre-included config shim to compile 32-bit VDSO sources in a 64-bit kernel build.
- Key symbols/deps: undefines `CONFIG_64BIT`, defines `BUILD_VDSO32`, `CONFIG_32BIT`, `CONFIG_GENERIC_ATOMIC64`, and `BUILD_VDSO32_64`.
- Study notes: this is not a standalone TU; it is injected via `-include`.

## `sources/bpf-next/arch/mips/vdso/elf.S`
- Purpose/integration: assembly-only ELF metadata for the VDSO: Linux version note and a synthetic MIPS ABI-flags section.
- Key symbols/deps: `ELFNOTE_START/END`, `__mips_abiflags` data in `.mips_abiflags`, and ISA/FP ABI encoding driven by preprocessor ISA/ABI macros rather than `CONFIG_*`.
- Study notes: `genvdso` later renames this section to `.MIPS.abiflags` and patches the section type.

## `sources/bpf-next/arch/mips/vdso/genvdso.c`
- Purpose/integration: host tool that patches ABI-flag sections in debug/stripped VDSOs, extracts required symbol offsets, and emits a C file embedding the stripped image plus `struct mips_vdso_image`.
- Key symbols/deps: ABI enum, required symbol table `vdso_symbols`, ELF mapping/validation in `map_vdso()`, architecture-dispatched `patch_vdso()` / `get_symbols()`, `vdso_mremap()` stub emission, and serialized image/page-array output.
- Risks/study notes: both debug and stripped images are mmapped writable and modified in place via `msync()`. The generated image stores symbol offsets taken from the unstripped file.

## `sources/bpf-next/arch/mips/vdso/genvdso.h`
- Purpose/integration: templated ELF32/ELF64 helpers used twice by `genvdso.c` to patch section headers and extract symbol offsets.
- Key symbols/deps: `patch_vdso()` renames `.mips_abiflags` to `.MIPS.abiflags`, assigns `SHT_MIPS_ABIFLAGS`, and rejects relocation sections; `get_symbols()` locates `SHT_SYMTAB`, determines ABI from class/flags, and prints required offsets into the generated C struct.
- Study notes: section walking is done generically through `ELF_BITS` macro expansion; there is no relocation processing by design.

## `sources/bpf-next/arch/mips/vdso/sigreturn.S`
- Purpose/integration: VDSO-provided signal-return trampolines.
- Key symbols/deps: `__vdso_rt_sigreturn` always, `__vdso_sigreturn` only for ABI32, both implemented as direct `syscall` sequences after loading the syscall number.
- Study notes: these are tiny ABI surface symbols that the kernel later locates by offset.

## `sources/bpf-next/arch/mips/vdso/vdso.lds.S`
- Purpose/integration: linker script for MIPS VDSO images across ABIs, defining layout, program headers, exported symbol versions, and discard policy.
- Key symbols/deps: `VDSO_VVAR_SYMS`, explicit output formats per ABI, manual `.mips_abiflags` placement, PT_MIPS_ABIFLAGS/REGINFO phdrs, symbol version block `LINUX_2.6`, and conditional export suppression when `CONFIG_MIPS_DISABLE_VDSO` is set.
- Risks/study notes: relocatable/data/bss sections are discarded aggressively; the script is tailored for a pure shared-object image mapped directly by the kernel.

## `sources/bpf-next/arch/mips/vdso/vgettimeofday.c`
- Purpose/integration: C wrappers exposing VDSO time APIs for MIPS64 and compat userspace.
- Key symbols/deps: ABI-specific definitions of `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_clock_getres`, and for non-ABI64 also `__vdso_clock_gettime64` / `__vdso_clock_getres_time64`, all delegating to generic `__cvdso_*` helpers from `vdso/gettime.h`.
- Study notes: `__vdso_gettimeofday` exists only when `CONFIG_MIPS_CLOCK_VSYSCALL` is enabled, explicitly letting libc fall back to syscalls otherwise.

## `sources/bpf-next/arch/nios2/Kbuild`
- Purpose/integration: top-level Nios II subdir build list.
- Key symbols/deps: always builds `kernel/`, `mm/`, and `platform/`; keeps `boot/` only in `subdir-` for cleaning support.
- Study notes: boot artifacts are special-case outputs, not part of the normal `obj-y` recursion.

## `sources/bpf-next/arch/nios2/Kconfig`
- Purpose/integration: main Nios II architecture Kconfig, defining core selects, MMU/boot/cmdline options, and advanced region-base overrides.
- Key symbols/deps: base `NIOS2` selects many generic facilities, fixed `NR_CPUS=1`, `NIOS2_ALIGNMENT_TRAP`, boot command-line controls (`CMDLINE_*`, `NIOS2_PASS_CMDLINE`, `NIOS2_CMDLINE_IGNORE_DTB`), link offset `NIOS2_BOOT_LINK_OFFSET`, and optional custom virtual-region bases.
- Study notes: this arch is explicitly non-SMP here. Region-base knobs shape the virtual mapping model used by low-level headers and boot code.

## `sources/bpf-next/arch/nios2/Kconfig.debug`
- Purpose/integration: debug-specific Nios II option for early printk.
- Key symbols/deps: `EARLY_PRINTK` defaults `y`, depends on `TTY`, and selects `SERIAL_CORE_CONSOLE`.
- Study notes: boot/compressed console code uses separate pre-kernel console logic; this Kconfig controls early kernel console support.

## `sources/bpf-next/arch/nios2/Makefile`
- Purpose/integration: Nios II arch make rules, default config, compiler flags, boot targets, install target, and arch help text.
- Key symbols/deps: `KBUILD_DEFCONFIG := 3c120_defconfig`, architecture-specific `-march`/feature flags, `LIBGCC` injection, `KBUILD_IMAGE := arch/nios2/boot/vmImage`, and explicit `vmImage`/`zImage` recipes via the boot subdir.
- Study notes: hardware multiply/divide/BMX/CDX/FPU support is translated directly into compiler flags from Kconfig.

## `sources/bpf-next/arch/nios2/boot/Makefile`
- Purpose/integration: produces U-Boot-style `vmImage` and `zImage` boot artifacts from `vmlinux`.
- Key symbols/deps: derives `UIMAGE_LOADADDR` from `_stext`, `UIMAGE_ENTRYADDR` from `_start`, builds `vmlinux.bin`, compresses to `vmlinux.gz`, wraps as `vmImage` via `uimage`, and builds `zImage` from the compressed subdir output.
- Study notes: this shows the split between U-Boot image creation and the self-decompressing image path.

## `sources/bpf-next/arch/nios2/boot/compressed/Makefile`
- Purpose/integration: links the self-decompressing Nios II boot stub plus compressed payload.
- Key symbols/deps: objects `head.o misc.o piggy.o`, custom linker flags, `piggy.o` built from raw gzip data with `ld --format binary --oformat elf32-littlenios2`, and final compressed `vmlinux`.
- Study notes: `vmlinux.scr` is an implicit dependency from elsewhere; this Makefile just assembles the decompressor image.

## `sources/bpf-next/arch/nios2/boot/compressed/console.c`
- Purpose/integration: minimal polled console implementation for the compressed boot stub, supporting either Altera JTAG UART or Altera UART depending on config/platform defines.
- Key symbols/deps: `my_ioremap()` via `CONFIG_NIOS2_IO_REGION_BASE`, JTAG UART register definitions and `jtag_putc()`, UART register definitions and `uart_putc()`, plus generic `puts()` and `console_init()`.
- Risks/study notes: build-time feature selection is purely macro-driven; if neither console backend is configured, output silently degrades to no-op.

## `sources/bpf-next/arch/nios2/boot/compressed/head.S`
- Purpose/integration: decompressor entry point. It disables interrupts, invalidates caches, self-relocates to linked address if needed, clears BSS, sets a temporary stack, calls `decompress_kernel`, flushes caches again, and jumps to the real kernel entry.
- Key symbols/deps: `_start`, relocation check via `nextpc`, cache loops using `initi/initd/flushd/flushi/flushp`, saved boot args in `r4-r7`, jump target `(CONFIG_NIOS2_MEM_BASE | CONFIG_NIOS2_KERNEL_REGION_BASE)`, and a fake bzImage header blob.
- Risks/study notes: output must not overlap the executing decompressor image, per file comment. Stack sizing assumes >32K is enough for decompression.

## `sources/bpf-next/arch/nios2/boot/compressed/misc.c`
- Purpose/integration: gzip decompressor support code for the compressed Nios II boot image, adapted around `lib/inflate.c`.
- Key symbols/deps: `fill_inbuf()`, `flush_window()`, local `memset`/`memcpy`, console inclusion via `"console.c"`, heap pointers `free_mem_ptr/free_mem_end_ptr`, `output_data` at kernel region base, and `decompress_kernel()` calling `makecrc()` and `gunzip()`.
- Risks/study notes: error handling is terminal and spins forever after printing. Heap size is fixed at `0x10000`, so decompressor memory assumptions are static here.

## `sources/bpf-next/arch/nios2/boot/compressed/vmlinux.lds.S`
- Purpose/integration: linker script for the self-decompressing Nios II boot image.
- Key symbols/deps: image start at `(CONFIG_NIOS2_MEM_BASE + CONFIG_NIOS2_BOOT_LINK_OFFSET) | CONFIG_NIOS2_KERNEL_REGION_BASE`, standard `.text/.rodata/.data/.got/.bss` layout, exported markers `_text`, `_etext`, `__bss_start`, `_end`, and `got_len`.
- Study notes: the explicit OR with kernel-region base matches the arch virtual mapping model.

## `sources/bpf-next/arch/nios2/boot/dts/Makefile`
- Purpose/integration: builds built-in DTBs for Nios II.
- Key symbols/deps: `dtb-y` from `CONFIG_BUILTIN_DTB_NAME` and wildcard expansion under `CONFIG_OF_ALL_DTBS`.
- Study notes: simple build glue; board DT selection is external to this file.

## `sources/bpf-next/arch/nios2/boot/install.sh`
- Purpose/integration: `make install` helper for Nios II, copying the kernel image and System.map into the install path and rotating old files.
- Key symbols/deps: moves `vmlinuz` to `vmlinuz.old`, `System.map` to `System.old`, writes new files, and calls `sync`.
- Risks/study notes: variables are unquoted, so whitespace in paths would be unsafe.

## `sources/bpf-next/arch/nios2/include/asm/Kbuild`
- Purpose/integration: declares exported/generated asm headers for the Nios II UAPI/build system.
- Key symbols/deps: generated syscall header `syscall_table_32.h` and multiple `generic-y` mappings to asm-generic headers.
- Study notes: shows which asm headers are arch-specific versus borrowed from generic infrastructure.

## `sources/bpf-next/arch/nios2/include/asm/asm-macros.h`
- Purpose/integration: reusable Nios II assembler macros for bit tests/manipulation, 32-bit immediates, and stack push/pop.
- Key symbols/deps: macros `ANDI32`, `ORI32`, `XORI32`, `BT*`, `TST*`, `PUSH`, and `POP`.
- Risks/study notes: several combined-immediate macros are worth reading carefully. `ORI32` appears to use `reg2` again in the low-half `ori`, which would discard the earlier `orhi` result; `ANDI32` similarly uses `movhi` followed by `movui`, which looks suspicious for full-width mask construction. The BTRBZ/BTRBNZ comment-to-branch behavior also deserves verification.

## `sources/bpf-next/arch/nios2/include/asm/asm-offsets.h`
- Purpose/integration: thin wrapper exposing generated asm offsets.
- Key symbols/deps: only includes `<generated/asm-offsets.h>`.
- Study notes: assembly code such as entry macros depends on this generated header.

## `sources/bpf-next/arch/nios2/include/asm/cache.h`
- Purpose/integration: cache geometry constants and cacheline-size definitions for Nios II.
- Key symbols/deps: derives cache sizes from Kconfig (`CONFIG_NIOS2_*CACHE_*`), fixes I-cache line shift at 5, sets `L1_CACHE_BYTES`, and defines `ARCH_DMA_MINALIGN`.
- Study notes: both cacheline-alignment marker macros are empty here.

## `sources/bpf-next/arch/nios2/include/asm/cacheflush.h`
- Purpose/integration: Nios II cache/TLB flush API declarations and helper macros.
- Key symbols/deps: declares flush routines for whole cache, mm/range/page, dcache/icache page helpers, vmap/vunmap hooks, user-page copy helpers, dcache-range invalidate/flush, and XArray-based mmap locking wrappers.
- Study notes: `PG_dcache_clean` reuses `PG_arch_1`, so page cleanliness is an arch-specific bit.

## `sources/bpf-next/arch/nios2/include/asm/cachetype.h`
- Purpose/integration: cache-type helper exposing whether D-cache aliases.
- Key symbols/deps: `cpu_dcache_is_aliasing()` evaluates `NIOS2_DCACHE_SIZE > PAGE_SIZE`.
- Study notes: simple but important for cache-maintenance policy.

## `sources/bpf-next/arch/nios2/include/asm/checksum.h`
- Purpose/integration: Nios II checksum interfaces and small inline asm helpers for checksum folding and TCP/UDP pseudo-header accumulation.
- Key symbols/deps: external `csum_partial`, `ip_fast_csum`, `ip_compute_csum`; inline `csum_fold()`, `csum_tcpudp_nofold()`, and `csum_tcpudp_magic()`.
- Study notes: register `r8` is used as an explicit carry scratch in the inline asm.

## `sources/bpf-next/arch/nios2/include/asm/cpuinfo.h`
- Purpose/integration: declares the arch `struct cpuinfo` and setup entry point.
- Key symbols/deps: fields cover CPU implementation string, feature booleans, cache sizes, TLB geometry, and key addresses; exports global `cpuinfo` and `setup_cpuinfo()`.
- Study notes: this is the main shape of per-CPU descriptive state for Nios II.

## `sources/bpf-next/arch/nios2/include/asm/delay.h`
- Purpose/integration: arch delay header layering Nios II specifics onto `asm-generic/delay.h`.
- Key symbols/deps: exports `loops_per_jiffy` and leaves `__bad_udelay` / `__bad_ndelay` undefined so misuse fails at link time.
- Study notes: actual busy-wait machinery is generic; this file supplies arch declarations only.

## `sources/bpf-next/arch/nios2/include/asm/elf.h`
- Purpose/integration: Nios II ELF ABI glue for exec/core-dump handling.
- Key symbols/deps: `elf_check_arch()` requires `EM_ALTERA_NIOS2`, `ELF_ET_DYN_BASE` is `0xD0000000`, `ARCH_HAS_SETUP_ADDITIONAL_PAGES`, and `ELF_CORE_COPY_REGS` maps `pt_regs` plus preceding `switch_stack` into the ELF regset layout.
- Study notes: `ELF_HWCAP` is zero and `ELF_PLATFORM` is `NULL`, so there is no extra userspace hwcap/platform string advertised here.

## `sources/bpf-next/arch/nios2/include/asm/entry.h`
- Purpose/integration: assembly macros for saving/restoring full interrupt frames and switch stacks on Nios II.
- Key symbols/deps: `SAVE_ALL`, `RESTORE_ALL`, `SAVE_SWITCH_STACK`, and `RESTORE_SWITCH_STACK`; uses `estatus` to detect user vs supervisor entry and may switch to the current task’s kernel stack.
- Study notes: `SAVE_ALL` stores both `orig_r2` and `orig_r7`, preserving syscall context.

## `sources/bpf-next/arch/nios2/include/asm/io.h`
- Purpose/integration: Nios II MMIO API declarations and physical/virtual address conversion helpers.
- Key symbols/deps: `IO_SPACE_LIMIT 0` because PCI is unsupported, `ioremap()`/`iounmap()` prototypes, `phys_to_virt()` via `CONFIG_NIOS2_KERNEL_REGION_BASE`, `virt_to_phys()` by clearing top 3 bits, and inclusion of `asm-generic/io.h`.
- Study notes: the mapping model is simple fixed-offset translation, consistent with boot code and console helpers.

## `sources/bpf-next/arch/nios2/include/asm/irq.h`
- Purpose/integration: minimal IRQ arch header for Nios II.
- Key symbols/deps: defines `NIOS2_CPU_NR_IRQS 32` and includes `asm-generic/irq.h`.
- Study notes: useful as the top-level IRQ-space size declaration for the architecture.
