## `sources/bpf-next/arch/powerpc/platforms/83xx/suspend-asm.S`
- Purpose/role: low-level MPC83xx deep-sleep entry/resume path; saves CPU/MMU/debug state, programs temporary BAT mappings, hands resume metadata to boot firmware via the first 8 bytes of RAM, then restores execution with `rfi`.
- Key symbols/deps: `mpc83xx_enter_deep_sleep`, `mpc83xx_deep_resume`, `mpc83xx_sleep_save_area`, the `SS_*` layout, BAT/HID/SPR accessors, `__flush_disable_L1`, `__inval_enable_L1`, `KERNELBASE`, `tophys()`, IMMR defaults and BAR resets.
- Risks/study notes: extremely hardware-coupled and ordering-sensitive; firmware contract on RAM[0..7] is implicit, HID2 accessor has a FIXME, and correctness depends on precise cache/TLB/MSR sequencing and SOC errata workarounds.

## `sources/bpf-next/arch/powerpc/platforms/83xx/suspend.c`
- Purpose/role: Linux-side suspend glue for MPC83xx PMC hardware; exposes standby vs deep-sleep, handles PCI agent wake semantics, saves a few SOC registers, and calls the assembly deep-sleep routine when needed.
- Key symbols/deps: `struct mpc83xx_pmc`, `mpc83xx_suspend_ops`, `pmc_probe`, `agent_thread_fn`, `fsl_deep_sleep()`, device-tree match table `pmc_match`, MMIO helpers `in_be32/out_be32`, `mpc6xx_enter_standby()`, `pm_suspend()`.
- Risks/study notes: shared global state (`deep_sleeping`, `wake_from_pci`, `pci_pm_state`) makes suspend sequencing race-prone; comments explicitly note userspace suspend vs PCI-agent suspend races on preempt/SMP kernels.

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_831x.c`
- Purpose/role: early SOC USB setup for MPC831x-family parts; configures SCCR clocking, pin mux for ULPI, and the USB controller control register based on DT `phy_type`/`dr_mode`.
- Key symbols/deps: `mpc831x_usb_cfg()`, `get_immrbase()`, `MPC83XX_*`/`MPC8315_*`/`MPC8308_*` pinmux masks from `mpc83xx.h`, DT nodes `"fsl-usb2-dr"` and IMMR compatibles.
- Risks/study notes: visible lifetime bug risk: `immr_node` is `of_node_put()` before later `of_device_is_compatible()` checks, so code appears to use a released node pointer; UTMI/ULPI handling is DT-driven and unsupported types fail with warning.

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_834x.c`
- Purpose/role: programs MPC834x USB DR/MPH shared clock and pinmux state from device tree, resolving which ports belong to DR vs MPH controllers.
- Key symbols/deps: `mpc834x_usb_cfg()`, SCCR/SICRL/SICRH masks from `mpc83xx.h`, DT nodes `"fsl-usb2-dr"` and `"fsl-usb2-mph"`, `phy_type`, `dr_mode`, `port0`, `port1`.
- Risks/study notes: conflict handling is warn-only if DR and MPH both claim a port; setup is one-shot board init, so DT correctness is critical.

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_837x.c`
- Purpose/role: minimal MPC837x USB bring-up; validates the DR node/PHY type, then programs IMMR clocking and pin mux.
- Key symbols/deps: `mpc837x_usb_cfg()`, DT `"fsl-usb2-dr"`, accepted `phy_type` values `"ulpi"`/`"serial"`, `clrsetbits_be32()` on SCCR/SICRL.
- Risks/study notes: no per-mode controller register programming beyond mux/clock; unsupported or missing DT properties immediately fail.

## `sources/bpf-next/arch/powerpc/platforms/85xx/Kconfig`
- Purpose/role: configuration surface for Freescale Book-E (`FSL_SOC_BOOKE`) platforms and board-specific machine selections under `arch/powerpc/platforms/85xx`.
- Key symbols/deps: top-level `FSL_SOC_BOOKE`, board configs like `MPC85xx_DS`, `CORENET_GENERIC`, `PPC_QEMU_E500`, implied/select relationships for `PPC_E500MC`, `SWIOTLB`, `PPC_I8259`, `FSL_ULI1575`, `GPIOLIB`, `GPIO_MPC8XXX`.
- Risks/study notes: many boards are differentiated only by DT/machine code while sharing the same SoC family; config selections strongly shape which helper code and fixups get built.

## `sources/bpf-next/arch/powerpc/platforms/85xx/Makefile`
- Purpose/role: build map for 85xx platform objects.
- Key symbols/deps: conditional object inclusion by board config; notable shared pieces are `common.o`, `smp.o`, optional `mpc85xx_pm_ops.o`, and `obj8259-y` reuse for DS/P2020.
- Risks/study notes: `mpc85xx_pm_ops.o` is excluded when `CONFIG_FSL_CORENET_RCPM=y`, reflecting mutually exclusive PM backends.

## `sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_qds.c`
- Purpose/role: machine definition for BSC9132 QDS; initializes MPIC, SMP, PCI primary host selection, and publishes common devices.
- Key symbols/deps: `define_machine(bsc9132_qds)`, `bsc913x_qds_pic_init()`, `bsc913x_qds_setup_arch()`, `mpc85xx_smp_init()`, `fsl_pci_assign_primary()`.
- Risks/study notes: thin board file; almost all behavior is delegated to common 85xx/PCI/MPIC infrastructure plus DT compatibility `"fsl,bsc9132qds"`.

## `sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_rdb.c`
- Purpose/role: machine definition for BSC9131 RDB with MPIC setup and common device publication.
- Key symbols/deps: `define_machine(bsc9131_rdb)`, `machine_device_initcall(bsc9131_rdb, mpc85xx_common_publish_devices)`, `udbg_progress`.
- Risks/study notes: even thinner than QDS variant; no PCI-primary or SMP setup here, so expected behavior depends on what generic code and DT provide.

## `sources/bpf-next/arch/powerpc/platforms/85xx/c293pcie.c`
- Purpose/role: machine definition for C293 PCIE board.
- Key symbols/deps: `define_machine(c293_pcie)`, `c293_pcie_pic_init()`, `c293_pcie_setup_arch()`, `fsl_pci_assign_primary()`, MPIC.
- Risks/study notes: `BUG_ON(mpic == NULL)` makes IRQ init non-recoverable; otherwise board file is straightforward glue.

## `sources/bpf-next/arch/powerpc/platforms/85xx/common.c`
- Purpose/role: common OF device publication and optional CPM2/QE support shared across many 85xx boards.
- Key symbols/deps: `mpc85xx_common_ids`, `mpc85xx_common_publish_devices()`, `mpc85xx_cpm2_pic_init()`, `mpc85xx_qe_par_io_init()`, DT probing for CPM2 PIC and `par_io`.
- Risks/study notes: the allowlist in `mpc85xx_common_ids` is the core integration point for board files; if a device compatible is missing here, it will not be instantiated by the common publisher.

## `sources/bpf-next/arch/powerpc/platforms/85xx/corenet_generic.c`
- Purpose/role: generic machine support for a wide range of CoreNet boards and hypervisor variants.
- Key symbols/deps: `corenet_generic_probe()`, `boards[]`, hypervisor `-hv` compatibility synthesis, `corenet_gen_pic_init()`, `corenet_gen_setup_arch()`, `of_platform_bus_probe()`, `ehv_pic_*`, `fsl_hv_*`.
- Risks/study notes: probe logic is DT-compatibility driven and also mutates `ppc_md` behavior for Freescale hypervisor guests; IRQ backend and timebase-sync behavior diverge materially in HV mode.

## `sources/bpf-next/arch/powerpc/platforms/85xx/ge_imp3a.c`
- Purpose/role: GE IMP3A board support with MPIC + cascaded FPGA PIC, PCI-primary selection heuristic, board-register mapping, and custom `/proc/cpuinfo` fields.
- Key symbols/deps: global `imp3a_regs`, `gef_pic_init()`, `ge_imp3a_pci_assign_primary()`, `mmio_nvram_init()`, board register readers like `ge_imp3a_get_pcb_rev()`.
- Risks/study notes: board-identification helpers assume `imp3a_regs` mapped successfully; PCI-primary selection hardcodes a resource-address heuristic (`0x9000` low bits).

## `sources/bpf-next/arch/powerpc/platforms/85xx/ksi8560.c`
- Purpose/role: Emerson KSI8560 board support, including CPLD-backed restart and CPM2 port/clock configuration.
- Key symbols/deps: `machine_restart()`, `ksi8560_pins[]`, `init_ioports()`, `mpc85xx_cpm2_pic_init()`, CPLD offsets like `KSI8560_CPLD_RCR1`.
- Risks/study notes: restart hard-resets via CPLD or hangs forever if CPLD mapping failed; CPM2 pin table is board-specific and central to serial/FCC functionality.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc8536_ds.c`
- Purpose/role: minimal machine file for MPC8536 DS.
- Key symbols/deps: `define_machine(mpc8536_ds)`, MPIC setup, `fsl_pci_assign_primary()`, `swiotlb_detect_4g()`.
- Risks/study notes: pure glue; any board quirks must live elsewhere.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx.h`
- Purpose/role: shared prototypes and small config-dependent stubs for 85xx platform helpers.
- Key symbols/deps: declarations for `mpc85xx_common_publish_devices()`, `mpc85xx_cpm2_pic_init()`, `mpc85xx_qe_par_io_init()`, `mpc85xx_8259_init()`.
- Risks/study notes: this header encodes optional-subsystem no-op behavior at compile time, simplifying board files.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_8259.c`
- Purpose/role: cascades an i8259 PIC behind MPIC for boards that still expose ISA-style interrupts.
- Key symbols/deps: `mpc85xx_8259_init()`, `mpc85xx_8259_cascade()`, DT compatible `"chrp,iic"`, `i8259_init()`, `irq_set_chained_handler()`.
- Risks/study notes: absence of the compatible node is silently tolerated as debug-only; DS/P2020-style boards depend on this for legacy southbridge interrupts.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_ds.c`
- Purpose/role: shared machine support for MPC8544 DS and MPC8572 DS boards.
- Key symbols/deps: `mpc85xx_ds_pic_init()`, `mpc85xx_ds_setup_arch()`, optional `MPIC_NO_RESET` for `"fsl,MPC8572DS-CAMP"`, `uli_init()`, `mpc85xx_8259_init()`.
- Risks/study notes: mixes MPIC, legacy i8259, PCI primary assignment, ULI southbridge init, and SMP; board behavior depends on both DT compatibility and optional PCI southbridge config.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_mds.c`
- Purpose/role: complex board support for MPC8568/8569/P1021 MDS, especially QE/UCC PHY reset and PHY errata fixups.
- Key symbols/deps: PHY fixup callbacks `mpc8568_fixup_125_clock()` and `mpc8568_mds_phy_fixups()`, `mpc85xx_mds_reset_ucc_phys()`, `mpc85xx_mds_qe_init()`, PMUXCR QE pinmux programming, `board_fixups()`.
- Risks/study notes: one of the more stateful board files; behavior depends on machine subtype, PHYLIB being built-in, QE support, BCSR layout, and manual DT scans for MDIO buses.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_pm_ops.c`
- Purpose/role: supplies `fsl_pm_ops` hooks for non-CoreNet-RCPM 85xx SMP/PM coordination, mainly timebase freeze plus optional CPU-offline hooks.
- Key symbols/deps: `mpc85xx_pm_ops`, `mpc85xx_setup_pmc()`, `mpc85xx_freeze_time_base()`, `qoriq_pm_ops`, GUTS `devdisr` bits `CCSR_GUTS_DEVDISR_TB0/TB1`.
- Risks/study notes: `irq_mask`, `irq_unmask`, and `cpu_up_prepare` are stubbed under `CONFIG_FSL_PMC`; hotplug paths rely on these hooks existing but they intentionally do little here.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_rdb.c`
- Purpose/role: shared machine support for multiple P102x/P1024/P1025 RDB-family boards.
- Key symbols/deps: `mpc85xx_rdb_setup_arch()`, `mpc85xx_qe_par_io_init()`, conditional PMUXCR QE muxing for `machine_is(p1025_rdb)`, many `machine_arch_initcall()` registrations.
- Risks/study notes: broad board aggregation reduces duplication but increases reliance on DT and `machine_is()` checks; QE pinmux is only applied for the P1025 path.

## `sources/bpf-next/arch/powerpc/platforms/85xx/mvme2500.c`
- Purpose/role: Artesyn MVME2500 board machine definition.
- Key symbols/deps: MPIC init, `fsl_pci_assign_primary()`, `define_machine(mvme2500)`.
- Risks/study notes: very small wrapper around common infrastructure.

## `sources/bpf-next/arch/powerpc/platforms/85xx/p1010rdb.c`
- Purpose/role: P1010 RDB board machine definition with custom early probe accepting both base and `-PB` compatibles.
- Key symbols/deps: `p1010_rdb_probe()`, `fsl_pci_assign_primary()`, MPIC init, `define_machine(p1010_rdb)`.
- Risks/study notes: probe is broader than a single exact DT compatible; otherwise glue-only.

## `sources/bpf-next/arch/powerpc/platforms/85xx/p1022_ds.c`
- Purpose/role: P1022 DS board support, dominated by DIU/video routing, pixel clock programming, and DT node disabling when video steals the local bus.
- Key symbols/deps: DIU helpers `p1022ds_set_monitor_port()`, `p1022ds_set_pixel_clock()`, `p1022ds_valid_monitor_port()`, local bus/LAW parsing in `lbc_br_to_phys()`, `early_param("video", early_video_setup)`, `diu_ops`.
- Risks/study notes: very hardware-specific and invasive: it rewrites LBC BR/OR registers, toggles PIXIS indirect mode, and mutates OF `status` properties at runtime; local-bus/DIU exclusivity is the core hazard.

## `sources/bpf-next/arch/powerpc/platforms/85xx/p1022_rdk.c`
- Purpose/role: lighter P1022 RDK board support with DIU pixel-clock programming and fixed DVI-only monitor policy.
- Key symbols/deps: `p1022rdk_set_pixel_clock()`, `p1022rdk_valid_monitor_port()`, `diu_ops`, `fsl_get_sys_freq()`, GUTS `clkdvdr`.
- Risks/study notes: far simpler than P1022 DS because it omits local-bus monitor switching; still depends on correct GUTS DT node and DIU build options.

## `sources/bpf-next/arch/powerpc/platforms/85xx/p1023_rdb.c`
- Purpose/role: P1023 RDB machine file with a BCSR tweak for RTC I2C segment selection.
- Key symbols/deps: `p1023_rdb_setup_arch()`, BCSR register 15 segment bits, optional `CONFIG_RTC_CLASS`, SMP and PCI primary init.
- Risks/study notes: BCSR mapping failure aborts setup early; RTC-specific board mux change only occurs when RTC support is built.

## `sources/bpf-next/arch/powerpc/platforms/85xx/p2020.c`
- Purpose/role: generic unified P2020 board support not tied to a single board DT compatible.
- Key symbols/deps: `p2020_probe()` checks for `/cpus/PowerPC,P2020@0`, `p2020_setup_arch()` runs SWIOTLB, PCI, ULI, SMP, and QE init, `mpc85xx_8259_init()`.
- Risks/study notes: probe heuristic is CPU-node based, so it intentionally matches many boards; that broadness is useful but can make platform selection less explicit.

## `sources/bpf-next/arch/powerpc/platforms/85xx/ppa8548.c`
- Purpose/role: Prodrive PPA8548 board support with custom `/proc/cpuinfo` reporting and a local device-publish list.
- Key symbols/deps: `ppa8548_show_cpuinfo()`, `declare_of_platform_devices()`, `of_bus_ids[]`, MPIC machine definition.
- Risks/study notes: publishes devices with a board-local OF list instead of `mpc85xx_common_publish_devices()`, so supported bus/device compatibles are narrower and explicit.

## `sources/bpf-next/arch/powerpc/platforms/85xx/qemu_e500.c`
- Purpose/role: paravirtualized generic QEMU e500 platform support.
- Key symbols/deps: `qemu_e500_pic_init()` with `MPIC_ENABLE_COREINT`, `qemu_e500_setup_arch()`, `define_machine(qemu_e500)` using `mpic_get_coreint_irq` and `e500_idle`.
- Risks/study notes: intentionally DT-driven but still hardcodes MPIC assumptions; good reference for the minimal virtualized 85xx path.

## `sources/bpf-next/arch/powerpc/platforms/85xx/sgy_cts1000.c`
- Purpose/role: standalone platform driver that wires a GPIO-based power button / halt mechanism for Servergy CTS-1000.
- Key symbols/deps: `gpio_halt_probe()`, child match `"sgy,gpio-halt"` under `"fsl,qoriq-gpio"`, workqueue `gpio_halt_wq`, `ppc_md.halt`, `pm_power_off`, `orderly_poweroff(true)`.
- Risks/study notes: mutates global halt/poweroff callbacks from a module driver; remove path blindly resets them to `NULL`, which can clobber other platform poweroff handlers.

## `sources/bpf-next/arch/powerpc/platforms/85xx/smp.c`
- Purpose/role: main 85xx SMP bring-up, timebase handoff, hotplug, and kexec coordination for e500/QorIQ-class systems.
- Key symbols/deps: `struct epapr_spin_table`, `smp_85xx_start_cpu()`, `smp_85xx_kick_cpu()`, `mpc85xx_give_timebase()/take_timebase()`, `mpc85xx_smp_init()`, `qoriq_pm_ops`, MPIC/doorbell selection, `cpu-release-addr`.
- Risks/study notes: highly sensitive low-level code around cache flushes, spin tables, reset sequencing, and PM hooks; behavior diverges across PPC32/PPC64, SMT vs non-SMT, hotplug, kexec, and CoreNet vs legacy PM backends.

## `sources/bpf-next/arch/powerpc/platforms/85xx/smp.h`
- Purpose/role: small interface header for 85xx SMP/PMC setup.
- Key symbols/deps: `mpc85xx_smp_init()`, `mpc85xx_setup_pmc()`, `CONFIG_SMP` no-op fallback.
- Risks/study notes: compile-time stubbing means some board files can call SMP init unconditionally.

## `sources/bpf-next/arch/powerpc/platforms/85xx/socrates.c`
- Purpose/role: Socrates board machine definition with cascaded custom FPGA PIC.
- Key symbols/deps: `socrates_pic_init()`, `socrates_fpga_pic_init(np)`, `fsl_pci_assign_primary()`, `define_machine(socrates)`.
- Risks/study notes: board IRQ functionality depends on the extra FPGA PIC node being present and correctly initialized.

## `sources/bpf-next/arch/powerpc/platforms/85xx/socrates_fpga_pic.c`
- Purpose/role: custom IRQ controller driver for the Socrates FPGA PIC, layered as an irq_domain plus chained handlers behind MPIC lines.
- Key symbols/deps: `fpga_irqs[]` routing/type table, `socrates_fpga_pic_chip`, `socrates_fpga_pic_host_ops`, `socrates_fpga_pic_cascade()`, register layout `FPGA_PIC_IRQCFG/IRQMASK`.
- Risks/study notes: routing is partly DT-provided via the third interrupt cell and partly constrained by the static table; code assumes level semantics and uses raw spinlocking around shared MMIO state.

## `sources/bpf-next/arch/powerpc/platforms/85xx/socrates_fpga_pic.h`
- Purpose/role: declaration header for the Socrates FPGA PIC init entrypoint.
- Key symbols/deps: `socrates_fpga_pic_init(struct device_node *pic)`.
- Risks/study notes: tiny but required to keep board file and PIC implementation decoupled.

## `sources/bpf-next/arch/powerpc/platforms/85xx/stx_gp3.c`
- Purpose/role: STX GP3 board support with MPIC + CPM2 PIC init and basic CPU info reporting.
- Key symbols/deps: `stx_gp3_pic_init()`, `stx_gp3_setup_arch()`, optional `cpm2_reset()`, `stx_gp3_show_cpuinfo()`.
- Risks/study notes: another straightforward board file; CPM2 enablement is the main differentiator.

## `sources/bpf-next/arch/powerpc/platforms/85xx/t1042rdb_diu.c`
- Purpose/role: early DIU helper for T1042 RDB, installing platform `diu_ops` for monitor-port selection and pixel-clock programming.
- Key symbols/deps: `t1042rdb_set_monitor_port()`, `t1042rdb_set_pixel_clock()`, `t1042rdb_valid_monitor_port()`, `early_initcall(t1042rdb_diu_init)`, DT nodes `"fsl,t1042rdb-cpld"` and `"fsl,t1040-scfg"`.
- Risks/study notes: visible issues: `setbits8(..., 0x01 << 8)` on an 8-bit register looks truncation-prone, and `t1042rdb_set_monitor_port()` does `of_node_put(cpld_node)` on a cached global node, so repeated calls may use a dropped reference.

## `sources/bpf-next/arch/powerpc/platforms/85xx/tqm85xx.c`
- Purpose/role: common machine support for several TQ Components TQM85xx boards.
- Key symbols/deps: multi-compatible `board[]`, MPIC + CPM2 PIC init, `tqm85xx_ti1520_fixup()` PCI quirk for TI CardBus controller, CPU info reporting.
- Risks/study notes: PCI fixup is guarded by `machine_is(tqm85xx)` to avoid cross-platform side effects; broad compatible list makes this a family board file.

## `sources/bpf-next/arch/powerpc/platforms/85xx/twr_p102x.c`
- Purpose/role: TWR-P1025 board support with QE pinmux/CPLD routing when QE-based Ethernet or serial is enabled.
- Key symbols/deps: `twr_p1025_setup_arch()`, `mpc85xx_qe_par_io_init()`, PMUXCR `MPC85xx_PMUXCR_QE(n)`, `par_io_config_pin()`/`par_io_data_set()`.
- Risks/study notes: mixed build-time and machine-time gating means QE-related muxing only happens under specific configs; board routing to QE is partly done by driving a CPLD pin low.

## `sources/bpf-next/arch/powerpc/platforms/85xx/xes_mpc85xx.c`
- Purpose/role: X-ES board-family support plus L2-cache recovery for old xMon firmware.
- Key symbols/deps: `xes_mpc85xx_fixups()`, `xes_mpc85xx_configure_l2()`, machine definitions for `xes_mpc8572`, `xes_mpc8548`, `xes_mpc8540`, SMP and PCI init.
- Risks/study notes: L2 fixup code writes cache-controller registers directly based on DT compatibles; this is a board-firmware workaround more than ordinary machine glue.

## `sources/bpf-next/arch/powerpc/platforms/86xx/Kconfig`
- Purpose/role: Kconfig menu for 86xx/e600-based boards and the hidden `MPC8641` SoC umbrella option.
- Key symbols/deps: board configs `GEF_PPC9A`, `GEF_SBC310`, `GEF_SBC610`, `MVME7100`; `MPC8641` default logic and selects for PCI/MPIC/UDBG.
- Risks/study notes: platform menu is small and board-focused; `MPC8641` is the actual common SoC capability switch.

## `sources/bpf-next/arch/powerpc/platforms/86xx/Makefile`
- Purpose/role: object build map for 86xx platforms.
- Key symbols/deps: always builds `pic.o common.o`, optional `mpc86xx_smp.o`, per-board objects keyed off Kconfig.
- Risks/study notes: simple layout; common PIC is shared by most boards.

## `sources/bpf-next/arch/powerpc/platforms/86xx/common.c`
- Purpose/role: common OF device publication and timebase initialization for 86xx platforms.
- Key symbols/deps: `mpc86xx_common_ids`, `mpc86xx_common_publish_devices()`, `mpc86xx_time_init()` enabling `HID0_TBEN` after zeroing TB.
- Risks/study notes: `time_init` is a distinct 86xx requirement and is installed by several machine definitions rather than globally.

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_ppc9a.c`
- Purpose/role: GE PPC9A board support with FPGA PIC cascade, board-register mapping, NVRAM init, `/proc/cpuinfo` enrichment, and NEC USB fixup.
- Key symbols/deps: `gef_ppc9a_init_irq()`, `gef_ppc9a_setup_arch()`, global `ppc9a_regs`, `gef_pic_init()`, `DECLARE_PCI_FIXUP_HEADER(... NEC_USB ...)`.
- Risks/study notes: all revision/geo-address helpers assume mapped FPGA regs; NEC fixup is board-guarded but otherwise writes hardcoded device config dwords.

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc310.c`
- Purpose/role: GE SBC310 board support analogous to PPC9A but with a different FPGA compatible and board register layout.
- Key symbols/deps: `gef_sbc310_init_irq()`, `sbc310_regs`, board ID/revision helpers, NEC USB fixup, `mpc86xx_time_init`.
- Risks/study notes: board-register interpretation is specific to this FPGA mapping; fixup only enables USB ports 1 and 2, unlike some other GE boards.

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc610.c`
- Purpose/role: GE SBC610 board support, again following the GE board pattern of FPGA PIC, board regs, NVRAM, and NEC USB quirk.
- Key symbols/deps: `gef_sbc610_init_irq()`, `sbc610_regs`, `gef_sbc610_show_cpuinfo()`, `gef_sbc610_nec_fixup()`.
- Risks/study notes: very similar to SBC310/PPC9A, but board register semantics and USB port policy differ.

## `sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx.h`
- Purpose/role: common declarations for 86xx PIC/SMP/time/device-publish helpers.
- Key symbols/deps: `mpc86xx_smp_init()`, `mpc86xx_init_irq()`, `mpc86xx_time_init()`, `mpc86xx_common_publish_devices()`.
- Risks/study notes: purely interface-level, but central to keeping the board files thin.

## `sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx_smp.c`
- Purpose/role: 86xx SMP secondary-core release and bring-up via reset-vector patching plus MCM port control.
- Key symbols/deps: `smp_86xx_release_core()`, `smp_86xx_kick_cpu()`, `__secondary_start_mpc86xx`, `patch_branch()`, `__secondary_hold_acknowledge`, `mpc86xx_smp_init()`.
- Risks/study notes: it temporarily rewrites the reset vector at `KERNELBASE + 0x100`, so correctness depends on tightly controlled early boot state and interrupt exclusion.

## `sources/bpf-next/arch/powerpc/platforms/86xx/mvme7100.c`
- Purpose/role: MVME7100 board support with BCSR interrupt masking and NEC USB host fixup.
- Key symbols/deps: `mvme7100_setup_arch()`, DT compatible `"artesyn,mvme7100-bcsr"`, masks for DS1375/MAX6649/abort IRQs, `mvme7100_probe()`.
- Risks/study notes: board-register mapping failure downgrades to warning; fixup pattern is similar to GE boards but keyed to this machine.

## `sources/bpf-next/arch/powerpc/platforms/86xx/pic.c`
- Purpose/role: shared 86xx IRQ init around MPIC, optionally cascading an i8259.
- Key symbols/deps: `mpc86xx_init_irq()`, `mpc86xx_8259_cascade()`, DT `"chrp,iic"`, `mpic_alloc()/mpic_init()`, `i8259_init()`.
- Risks/study notes: common PIC init is a central integration point for 86xx boards; i8259 absence is tolerated, implying some boards run MPIC-only.

## `sources/bpf-next/arch/powerpc/platforms/8xx/Kconfig`
- Purpose/role: board, CPM, microcode-patch, GPIO, and advanced TLB configuration for MPC8xx platforms.
- Key symbols/deps: machine choice (`MPC885ADS`, `MPC86XADS`, `PPC_EP88XC`, etc.), `CPM1`, secondary Ethernet options, microcode patch options (`USB_SOF_UCODE_PATCH`, `SMC_UCODE_PATCH`, etc.), `8xx_GPIO`, pinned-TLB controls.
- Risks/study notes: this menu directly drives low-level CPM behavior and even selects alternate microcode blobs; some options trade functionality against TLB capacity or UART/Ethernet multiplexing.

## `sources/bpf-next/arch/powerpc/platforms/8xx/Makefile`
- Purpose/role: build map for 8xx platform support.
- Key symbols/deps: core pieces `m8xx_setup.o`, `machine_check.o`, `pic.o`, optional `cpm1.o`/`cpm1-ic.o`, `micropatch.o`, and board setup objects keyed by machine config.
- Risks/study notes: `CONFIG_UCODE_PATCH` materially changes CPM initialization by pulling in `micropatch.o`.

## `sources/bpf-next/arch/powerpc/platforms/8xx/adder875.c`
- Purpose/role: board support for the Analogue & Micro Adder MPC875, mostly CPM pin mux and common OF-device publishing.
- Key symbols/deps: `adder875_pins[]`, `init_ioports()`, `cpm_reset()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, `define_machine(adder875)`.
- Risks/study notes: board functionality is pin-table driven; FEC1/FEC2 MII selection is done by direct CPM register clear.

## `sources/bpf-next/arch/powerpc/platforms/8xx/cpm1-ic.c`
- Purpose/role: platform driver implementing the CPM1 interrupt controller as an irq_domain with a chained parent IRQ, plus a trivial CPM error IRQ handler.
- Key symbols/deps: `struct cpm_pic_data`, `cpm_pic_probe()`, `cpm_get_irq()`, `cpm_cascade()`, register fields `cpic_cicr/cimr/cisr/civr`, drivers `cpm_pic_driver` and `cpm_error_driver`.
- Risks/study notes: interrupt-vector extraction depends on CPM-specific register semantics; the cascade path does not visibly guard against invalid/spurious results before `generic_handle_irq()`.

## `sources/bpf-next/arch/powerpc/platforms/8xx/cpm1.c`
- Purpose/role: core CPM1 runtime support: reset, command submission, BRG programming, pinmux helpers, and optional GPIO-lib integration for CPM ports.
- Key symbols/deps: globals `cpmp` and `mpc8xx_immr`, `cpm_reset()`, `cpm_command()`, `cpm_setbrg()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, optional `cpm1_gpiochip_add16()/add32()`.
- Risks/study notes: foundational file for 8xx boards and drivers; command issuing is spinlock-protected with polling timeout, and GPIO code relies on shadow copies of data registers for safe bit updates.

## `sources/bpf-next/arch/powerpc/platforms/8xx/ep88xc.c`
- Purpose/role: Embedded Planet EP88xC board support including CPM pinmux and BCSR-controlled PHY/SCC enabling.
- Key symbols/deps: `ep88xc_pins[]`, `ep88xc_setup_arch()`, global `ep88xc_bcsr`, BCSR bit macros for SCC2/PHY/USB.
- Risks/study notes: setup directly powers/enables PHYs through BCSR writes; USB-related pin definitions exist but visible setup only toggles SCC2 and PHY enables.

## `sources/bpf-next/arch/powerpc/platforms/8xx/m8xx_setup.c`
- Purpose/role: core 8xx timer/RTC/restart support, including decrementer calibration from DT frequencies and keep-alive register unlock sequences.
- Key symbols/deps: `mpc8xx_calibrate_decr()`, `get_freq()`, `mpc8xx_set_rtc_time()`, `mpc8xx_get_rtc_time()`, `mpc8xx_restart()`, IMMR SIT/clock-reset registers.
- Risks/study notes: this is the main non-board-specific runtime setup for 8xx; it assumes intimate knowledge of keep-alive lock semantics and timer interrupt wiring.

## `sources/bpf-next/arch/powerpc/platforms/8xx/machine_check.c`
- Purpose/role: minimal 8xx machine-check handler.
- Key symbols/deps: `machine_check_8xx()`, `regs->msr`, `regs->nip`, `regs->dar`, optional `bad_page_fault(regs, SIGBUS)` under `CONFIG_PCI`.
- Risks/study notes: PCI builds special-case machine checks into SIGBUS delivery, which the comment itself calls a wart.

## `sources/bpf-next/arch/powerpc/platforms/8xx/micropatch.c`
- Purpose/role: installs Motorola-supplied CPM microcode patches selected by Kconfig, and adjusts CPM parameter RAM bases to match the patch.
- Key symbols/deps: `patch_params`, patch arrays `patch_2000/2f00/2e00`, `cpm_load_patch()`, per-config relocation of IIC/SPI/SMC parameter RAM.
- Risks/study notes: ABI-relevant low-level firmware data; the chosen Kconfig patch changes CPM internal layout and can affect drivers expecting default parameter RAM locations.

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads.h`
- Purpose/role: BCSR bit definitions for MPC86xADS board support.
- Key symbols/deps: `BCSR1_*`, `BCSR4_*`, `BCSR5_*`.
- Risks/study notes: header only, but these masks drive board reset/power/PHY enable logic in setup code.

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc86xads_setup.c`
- Purpose/role: MPC86xADS board setup with CPM pin mux, clock routing, and BCSR enablement of serial/Ethernet.
- Key symbols/deps: `mpc866ads_pins[]`, `init_ioports()`, `mpc86xads_setup_arch()`, BCSR mapping `"fsl,mpc866ads-bcsr"`, `clrbits32()` on serial/Ethernet enable bits.
- Risks/study notes: a classic 8xx board file; direct BCSR changes gate external interfaces, so DT node presence is essential.

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads.h`
- Purpose/role: BCSR bit definitions for MPC885ADS support, mirroring the MPC86xADS header plus `fsl_soc.h` include.
- Key symbols/deps: same `BCSR1_*`, `BCSR4_*`, `BCSR5_*` masks.
- Risks/study notes: used by board setup to drive PHY resets, serial muxing, and USB/Ethernet enables.

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc885ads_setup.c`
- Purpose/role: MPC885ADS board setup with CPM pin mux, PHY reset sequencing, serial/Ethernet multiplexing, and DT node detachment for overlapping SCC3/SMC1 register blocks.
- Key symbols/deps: `mpc885ads_pins[]`, `CONFIG_MPC8xx_SECOND_ETH_*`, `bcsr`/`bcsr5`, BCSR resets for MII1/MII2, `of_detach_node(np)` on either SCC3 serial or Ethernet node.
- Risks/study notes: important visible integration detail: hardware multiplexing is reflected back into the live device tree by detaching one conflicting node, so driver visibility depends on this setup path.

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc8xx.h`
- Purpose/role: shared prototypes for 8xx restart, timer, RTC, and IRQ helpers.
- Key symbols/deps: `mpc8xx_restart()`, `mpc8xx_calibrate_decr()`, `mpc8xx_set_rtc_time()`, `mpc8xx_get_rtc_time()`, `mpc8xx_get_irq()`.
- Risks/study notes: small interface header, central to board files.

## `sources/bpf-next/arch/powerpc/platforms/8xx/pic.c`
- Purpose/role: primary 8xx SIU interrupt controller implementation.
- Key symbols/deps: globals `mpc8xx_pic_host`, `mpc8xx_cached_irq_mask`, `siu_reg`; handlers `mpc8xx_mask_irq/unmask_irq/ack/end_irq`, `mpc8xx_set_irq_type()`, `mpc8xx_pic_init()`, `mpc8xx_get_irq()`.
- Risks/study notes: only some external IRQ senses are programmable; code maps DT interrupt specifiers into SIU semantics and manually caches the mask register.

## `sources/bpf-next/arch/powerpc/platforms/8xx/pic.h`
- Purpose/role: local declarations for the 8xx PIC plus a helper for level-mask encoding.
- Key symbols/deps: `mpc8xx_pic_init()`, `mpc8xx_get_irq()`, `mk_int_int_mask()`.
- Risks/study notes: tiny, but the helper documents that some internal interrupt registers use bitmasks rather than IRQ numbers.

## `sources/bpf-next/arch/powerpc/platforms/8xx/tqm8xx_setup.c`
- Purpose/role: TQM8xx board-family setup using CPM pin configuration and a DT alias check to decide whether FEC pins need enabling.
- Key symbols/deps: `tqm8xx_pins[]`, `tqm8xx_fec_pins[]`, `init_ioports()`, `of_find_property(..., "ethernet1", ...)`, `cpm_reset()`.
- Risks/study notes: interesting DT-driven hardware decision: presence of the `ethernet1` alias controls whether extra FEC pins are muxed.

## `sources/bpf-next/arch/powerpc/platforms/Kconfig`
- Purpose/role: top-level platform menu aggregating per-platform Kconfigs and common platform-wide options.
- Key symbols/deps: `source "arch/powerpc/platforms/.../Kconfig"` lines, shared config symbols like `MPIC`, `PPC_I8259`, `CPM2`, `FSL_ULI1575`, `QE_GPIO`, `GEN_RTC`, `MCU_MPC8349EMITX`.
- Risks/study notes: this file is the platform composition root; it also defines cross-platform infrastructure knobs that the board directories rely on.

## `sources/bpf-next/arch/powerpc/platforms/Makefile`
- Purpose/role: top-level build routing into platform subdirectories and `fsl_uli1575.o`.
- Key symbols/deps: `obj-$(CONFIG_...) += <subdir>/` for each platform family, including `8xx/`, `83xx/`, `85xx/`, `86xx/`, `amigaone/`, `book3s/`.
- Risks/study notes: build inclusion is entirely config-driven; useful as the directory-level integration map.

## `sources/bpf-next/arch/powerpc/platforms/amigaone/Kconfig`
- Purpose/role: machine config for Eyetech AmigaOne / MAI Teron.
- Key symbols/deps: `AMIGAONE`, depends on `PPC_BOOK3S_32 && BROKEN_ON_SMP`, selects `PPC_I8259`, `PPC_INDIRECT_PCI`, `NOT_COHERENT_CACHE`, `CHECK_CACHE_COHERENCY`, `DEFAULT_UIMAGE`.
- Risks/study notes: the selects already hint at unusual hardware constraints, especially incoherent-cache handling.

## `sources/bpf-next/arch/powerpc/platforms/amigaone/Makefile`
- Purpose/role: build map for the AmigaOne platform.
- Key symbols/deps: always builds `setup.o`.
- Risks/study notes: single-file platform.

## `sources/bpf-next/arch/powerpc/platforms/amigaone/setup.c`
- Purpose/role: complete AmigaOne platform setup: PCI host bridge discovery, i8259 IRQ init, ISA legacy resource reservation, firmware-style restart, and probe-time CPU/DMA quirks.
- Key symbols/deps: `amigaone_add_bridge()`, `amigaone_discover_phbs()`, `amigaone_init_IRQ()`, `amigaone_restart()`, `amigaone_probe()`, `setup_indirect_pci()`, `i8259_init()`, `__flush_disable_L1()`.
- Risks/study notes: deliberately clears `CPU_FTR_NEED_COHERENT` because coherent access hangs the system; restart jumps to firmware via `rfi`, and PCI discovery assumes MAI Articia-S host bridge layout.

## `sources/bpf-next/arch/powerpc/platforms/book3s/Kconfig`
- Purpose/role: Book3S platform-local Kconfig currently exposing VAS support.
- Key symbols/deps: `PPC_VAS`, depends on PowerNV/pSeries and 64K pages.
- Risks/study notes: tiny file; mostly a placeholder for this platform subgroup.

## `sources/bpf-next/arch/powerpc/platforms/book3s/Makefile`
- Purpose/role: Book3S platform-local build file.
- Key symbols/deps: builds `vas-api.o` when `CONFIG_PPC_VAS`.
- Risks/study notes: minimal integration point for the subgroup.
