## `sources/bpf-next/arch/arm/mach-omap2/sr_device.c`
Purpose: early SmartReflex instance discovery/setup for OMAP3/4/DRA7, including eFuse-derived `nvalue_table` population. Key symbols are `sr_set_nvalues()`, `sr_init_by_name()`, `omap_devinit_smartreflex()`, and extern `omap_sr_pdata[]`; dependencies are voltage-domain lookup/table APIs, control-register reads, hwmod iteration, and SmartReflex constants. Integration role: binds SR instance names like `smartreflex_mpu/core/iva` to `struct omap_sr_data` and per-domain voltage tables during init. Risks/study: silent partial init on allocation/table lookup failures, name-based matching is brittle, and OMAP4’s 24-bit eFuse path is alignment-sensitive.

## `sources/bpf-next/arch/arm/mach-omap2/sram.c`
Purpose: detect, map, clear, and manage executable on-chip SRAM, plus copy critical routines there with `fncpy`. Important symbols are SRAM geometry globals, `omap_sram_push_address()`, `omap_sram_push()`, `omap_detect_sram()`, `omap2_map_sram()`, and SoC-specific init hooks that populate function pointers like `_omap2_sram_ddr_init`. Integration role: provides callable SRAM-resident helpers for SDRAM/PRCM transitions when normal SDRAM may be unavailable; depends on CPU-type probes, MMU page permission helpers, and assembly stubs from `sram242x.S`/`sram243x.S`. Risks/study: very hardware-specific security/firewall assumptions, no rich error propagation from push/init paths, and cacheability differences on OMAP3 are critical to avoid hangs.

## `sources/bpf-next/arch/arm/mach-omap2/sram.h`
Purpose: public interface for SRAM-resident helpers and the SRAM manager. It declares the copied wrapper APIs (`omap2_sram_ddr_init`, `omap2_sram_reprogram_sdrc`, `omap2_set_prcm`), raw assembly entrypoints plus `_sz` symbols, restore/init hooks, PM-dependent `omap_push_sram_idle()`, and fixed SRAM physical bases. Integration role: ties C init code to assembly blobs and any callers needing SRAM-executed memory/clock reprogramming. Risks/study: ABI depends on assembly symbol signatures and exact size symbols remaining synchronized.

## `sources/bpf-next/arch/arm/mach-omap2/sram242x.S`
Purpose: OMAP242x SRAM-only assembly routines for DDR init, SDRC timing reprogramming, and PRCM/DPLL changes while SDRAM access is unsafe. Important entrypoints are `omap242x_sram_ddr_init`, `omap242x_sram_reprogram_sdrc`, `omap242x_sram_set_prcm`, each paired with `*_sz`; they directly program CM/PRCM/SDRC registers and use busy-wait timing loops. Integration role: copied into SRAM by `sram.c` and invoked through C wrappers during low-level frequency/voltage transitions. Risks/study: comments correctly flag TLB/cache hazards; any control-flow/data-access change can brick suspend/clock switching paths intermittently.

## `sources/bpf-next/arch/arm/mach-omap2/sram243x.S`
Purpose and structure mirror `sram242x.S` for OMAP243x register layout. Key differences are the `OMAP2430_*`/`OMAP243X_*` address macros used in the same three entrypoints and timing loops. Integration role and risks are the same: this is binary-tooling-relevant firmware-style code whose correctness depends on exact register programming and never faulting while SDRAM is unstable.

## `sources/bpf-next/arch/arm/mach-omap2/ti81xx-restart.c`
Purpose: implement TI81xx reboot by asserting a cold-reset bit in PRM and spinning forever. Main symbol is `ti81xx_restart()`, depending on `omap2_prm_set_mod_reg_bits()` and SoC PRM offsets. Integration role: architecture restart callback for these SoCs. Risk/study: no timeout or fallback path; assumes reset always succeeds.

## `sources/bpf-next/arch/arm/mach-omap2/ti81xx.h`
Purpose: central TI81xx base-address constants, including SCM/CTRL/PRCM/interrupt controller and a TAP-base workaround for revision probing. Integration role: feeds shared OMAP code that expects TAP-relative device-ID access. Risks/study: small but ABI-sensitive; the TAP-base adjustment is a compatibility hack worth preserving.

## `sources/bpf-next/arch/arm/mach-omap2/timer.c`
Purpose: initialize the OMAP5/DRA7 realtime/master counter and publish the derived architectural timer frequency via secure monitor call. Key symbols are `realtime_counter_init()`, `set_cntfreq()`, `omap5_realtime_timer_init()`, plus numerator/denominator programming and the DRA7 erratum i856 workaround using bootstrap bits. Integration role: bridges clock framework, control-register probing, secure firmware (`omap_smc1`), and generic `timer_probe()`. Risks/study: timing math is hardware-defined and rate-dependent; wrong sysclk or erratum detection skews system time globally.

## `sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.c`
Purpose: board-side setup for a TUSB6010 MUSB device on GPMC, including async/sync CS programming and runtime retiming when the chip clock source changes. Important symbols are `tusb_set_async_mode()`, `tusb_set_sync_mode()`, `tusb6010_platform_retime()`, static `tusb_device`, and `tusb6010_setup_interface()`. Integration role: allocates/programs two GPMC chip-select windows, fills platform resources/data, and registers the `musb-tusb` platform device. Risks/study: global static state assumes a single device, `dmachan` is unused here, and failures can leave partially requested/programmed GPMC CS regions.

## `sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.h`
Purpose: declaration of `tusb6010_setup_interface()` for board files. Integration role: narrow API boundary between board init and the GPMC/TUSB6010 setup implementation. Risk/study: interface includes `dmachan` although the implementation does not consume it in this file.

## `sources/bpf-next/arch/arm/mach-omap2/vc.c`
Purpose: core Voltage Controller logic for OMAP3/4+, covering channel config, PMIC I2C config/timing, pre/post-scale helpers, bypass scaling, and sleep/off signaling setup. Important symbols include `omap_vc_init_channel()`, `omap_vc_pre_scale()`, `omap_vc_bypass_scale()`, `omap3_vc_set_pmic_signaling()`, `omap4_vc_set_pmic_signaling()`, plus the OMAP3/OMAP4 timing calculators and mutant/default `cfg_channel` bit layouts. Integration role: sits between `struct voltagedomain`, PMIC descriptors, PRM/SCRM registers, and VP update logic. Risks/study: many static one-time globals (`vc`, `initialized`) make ordering and multi-domain behavior subtle; timing math and PMIC register/address assumptions are board-critical.

## `sources/bpf-next/arch/arm/mach-omap2/vc.h`
Purpose: shared VC register-layout/types and API declarations. Key types are `struct omap_vc_common` and `struct omap_vc_channel`, with flags `OMAP_VC_CHANNEL_DEFAULT` and `OMAP_VC_CHANNEL_CFG_MUTANT`; it also exports per-SoC channel/parameter instances and VC scaling APIs. Integration role: contract between generic VC code, SoC data tables, and voltage-domain definitions. Risks/study: many fields are masks/shifts packed into `u8`, so register-offset/bitfield width assumptions are part of the ABI.

## `sources/bpf-next/arch/arm/mach-omap2/vc3xxx_data.c`
Purpose: OMAP3 VC static data tables. It defines `omap3_vc_common`, channel descriptors `omap3_vc_mpu/core`, and default VC voltage parameters (`omap3_*_vc_data`) for on/onlp/ret/off states. Integration role: plugged into OMAP3 voltage-domain objects to let generic `vc.c` operate with 34xx register layouts. Risk/study: policy defaults are hard-coded and board-independent here.

## `sources/bpf-next/arch/arm/mach-omap2/vc44xx_data.c`
Purpose: OMAP4 VC static data tables. Key pieces are `omap4_vc_common`, channel instances for `mpu/iva/core`, the MPU “mutant” cfg-channel flag, and shared OMAP4 voltage-state defaults. Integration role: the data backbone for generic VC init/scaling on 44xx/OMAP5 paths that reuse the 44xx channel model. Risks/study: OMAP5 reuse of OMAP4 VC shapes elsewhere means these definitions are effectively cross-generation ABI.

## `sources/bpf-next/arch/arm/mach-omap2/voltage.c`
Purpose: top-level voltage-domain registry and common helpers for reading/resetting/scaling voltages, looking up tables, attaching PMIC info, and late init of VC/VP. Important symbols are `voltdm_list`, `voltdm_scale()`, `omap_voltage_late_init()`, `voltdm_lookup()`, and `voltdm_init()`. Integration role: central orchestrator that wires SoC-specific voltage-domain objects to clock-derived timing, VC init, and VP init. Risks/study: late init overwrites `voltdm->scale` with VC then VP if both exist, so effective scaling path depends on field presence/order; table lookup rounds target voltages upward to the next declared OPP entry.

## `sources/bpf-next/arch/arm/mach-omap2/voltage.h`
Purpose: core voltage-domain type definitions and public APIs. Important structures are `struct voltagedomain`, `struct omap_voltdm_pmic`, `struct omap_vfsm_instance`, `struct omap_vp_param`, and `struct omap_vc_param`; it also exposes per-family init entrypoints and min/max constants used by VP data. Integration role: umbrella header connecting VC, VP, PMIC conversion callbacks, register accessors, and OPP voltage tables. Risks/study: `sys_clk` is a name/rate union, so init phases must respect the name-then-rate lifecycle.

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains2xxx_data.c`
Purpose: minimal OMAP2 voltage-domain registration data. It defines only non-scalable `core` and `wakeup` domains and registers them in `omap2xxx_voltagedomains_init()`. Integration role: provides names for lookup without VC/VP machinery. Risk/study: intentionally sparse; no scaling metadata means generic late-init will skip them.

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains3xxx_data.c`
Purpose: OMAP3/AM35xx voltage-domain definitions and family init. Key symbols are scalable `omap3_voltdm_mpu`/`core`, VFSM layouts, optional OPP voltage-table selection under `CONFIG_PM_OPP`, and assignment of `vp_param`/`vc_param` before `voltdm_init()`. Integration role: binds OMAP3 PRM accessors, VC/VP instances, sysclk name `sys_ck`, and OPP tables into the generic voltage framework. Risks/study: AM35xx uses stub domains with only names, so callers must not assume scalability across all “OMAP3-like” boards.

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains44xx_data.c`
Purpose: OMAP4 voltage-domain definitions for `mpu`, `iva`, `core`, and `wakeup`. It supplies VFSM offsets for retention/off timing registers, OPP-table selection for 443x/446x, and attaches OMAP4 VP/VC parameter blocks before registration. Integration role: concrete per-domain objects consumed by `voltage.c`, `vc.c`, and `vp.c`. Risks/study: only 443x/446x OPP data is selected here; unsupported revisions would need external handling.

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains54xx_data.c`
Purpose: OMAP5 voltage-domain registration using mostly OMAP4 VC/VP accessors/data structures. It defines `mpu`, `mm`, `core`, and `wkup`, with only `voltsetup_reg` fields and sysclk name `sys_clkin`. Integration role: lightweight bridge layer reusing existing OMAP4 VC/VP machinery for OMAP54xx PRM offsets. Risks/study: no OPP/VC/VP parameter assignment is visible here, so correct behavior depends on other init code not shown.

## `sources/bpf-next/arch/arm/mach-omap2/vp.c`
Purpose: generic Voltage Processor init and force-update scaling. Important symbols are `_vp_set_init_voltage()`, `omap_vp_init()`, `omap_vp_forceupdate_scale()`, `omap_vp_enable()`, and `omap_vp_disable()`, with tight coupling to PMIC conversion callbacks and VP transaction-done ops. Integration role: alternative/augmented scaling path layered on top of VC pre/post-scale and voltage tables. Risks/study: transaction polling is timeout-based and tolerant of failures, but scaling can still proceed with logged errors; caller-visible behavior depends on VP status/interrupt semantics.

## `sources/bpf-next/arch/arm/mach-omap2/vp.h`
Purpose: VP shared types/constants/API. Key types are `struct omap_vp_ops`, `struct omap_vp_common`, and `struct omap_vp_instance`; it exports per-SoC VP instances/params and scaling/control functions. Integration role: compile-time contract between generic VP logic, SoC VP data tables, and voltage domains. Risks/study: similar to VC, register offsets are `u8` and masks/shifts are packed, so TRM alignment matters.

## `sources/bpf-next/arch/arm/mach-omap2/vp3xxx_data.c`
Purpose: OMAP3 VP static data. It defines `omap3_vp_ops`, `omap3_vp_common`, per-domain VP instances for MPU/CORE, and their min/max voltage parameter blocks. Integration role: plugs OMAP3 transaction-done handling and register layout into generic `vp.c`. Risks/study: no runtime policy here; correctness hinges on matching PRM offset/mask constants.

## `sources/bpf-next/arch/arm/mach-omap2/vp44xx_data.c`
Purpose: OMAP4 VP static data for MPU/IVA/CORE. It mirrors OMAP3 structure but uses 44xx register constants and three VP instances. Integration role: supplies the per-domain VP metadata used by OMAP4/5 voltage-domain objects. Risks/study: OMAP5 reuse elsewhere means 44xx definitions become a shared dependency beyond pure 44xx.

## `sources/bpf-next/arch/arm/mach-omap2/wd_timer.c`
Purpose: OMAP2+ watchdog disable/reset helpers that compensate for the watchdog re-arming after OCP softreset on older SoCs. Important symbols are `omap2_wd_timer_disable()` and `omap2_wd_timer_reset()`, using raw SPR/WPS register sequencing plus `omap_hwmod_softreset()`/status polling. Integration role: board/hwmod init path helper for safe watchdog module reset. Risks/study: assumes specific register semantics and that `omap_hwmod` class metadata is populated correctly; mis-sequencing can reboot the system.

## `sources/bpf-next/arch/arm/mach-omap2/wd_timer.h`
Purpose: prototypes for watchdog disable/reset helpers. Integration role: thin interface between hwmod consumers and `wd_timer.c`. Risk/study: none beyond coupling to `struct omap_hwmod`.

## `sources/bpf-next/arch/arm/mach-orion5x/Kconfig`
Purpose: build-time feature matrix for Orion5x SoCs and legacy/DT board targets. Important configuration points are `ARCH_ORION5X`, `ARCH_ORION5X_DT`, and per-board machine options with `ATAGS` or DT dependencies/selects. Integration role: controls which board files and platform support code from this subtree are compiled. Risks/study: mixed legacy-board and DT support means config combinations matter for initialization paths.

## `sources/bpf-next/arch/arm/mach-orion5x/Makefile`
Purpose: object selection for Orion5x machine support. It always builds common platform pieces (`common.o`, `pci.o`, `irq.o`, `mpp.o`) and conditionally adds board setup files based on Kconfig symbols. Integration role: build glue corresponding directly to `Kconfig` options. Risks/study: `LINKSTATION_PRO` reuses `kurobox_pro-setup.o`, so changes there affect two machines.

## `sources/bpf-next/arch/arm/mach-orion5x/board-d2net.c`
Purpose: DT-era LaCie d2 Network board-specific LED setup. Key pieces are GPIO constants, `d2net_leds`, lookup table `d2net_leds_gpio_table`, `d2net_gpio_leds_init()`, and `d2net_init()`. Integration role: adds a blink-control GPIO side effect plus registers a `leds-gpio` device when `board-dt.c` detects `"lacie,d2-network"`. Risks/study: flash-write notice indicates board support is intentionally incomplete.

## `sources/bpf-next/arch/arm/mach-orion5x/board-dt.c`
Purpose: generic Orion5x DT machine descriptor and init flow. Important symbols are `orion5x_auxdata_lookup`, `orion5x_dt_init()`, DT compat list, and `DT_MACHINE_START`; it sets up MBUS/windows, applies a 5281 D0 WFI workaround, calls optional per-board DT init helpers, then populates OF devices. Integration role: the modern DT entrypoint for Orion5x. Risks/study: still uses `of_dev_auxdata`, so platform-device naming compatibility remains significant.

## `sources/bpf-next/arch/arm/mach-orion5x/board-mss2.c`
Purpose: Maxtor Shared Storage II extras: PCI init wrapper and custom power-off via soft reset into U-Boot idle behavior. Key symbols are `mss2_pci_map_irq()`, `mss2_pci_init()`, `mss2_power_off()`, and `mss2_init()`. Integration role: legacy machine-specific hooks, with `mss2_init()` also callable from DT flow. Risks/study: “power off” is really a reset-based handoff to bootloader policy, not hardware power removal.

## `sources/bpf-next/arch/arm/mach-orion5x/board-rd88f5182.c`
Purpose: DT board-specific PCI IRQ wiring for the Marvell RD-88F5182 NAS reference design. It configures GPIO IRQ pins in `rd88f5182_pci_preinit()`, maps slot/pin combinations in `rd88f5182_pci_map_irq()`, and registers a `subsys_initcall` PCI setup. Integration role: complements generic Orion PCI code with board routing details. Risks/study: manual GPIO request/error handling is duplicated and board-specific.

## `sources/bpf-next/arch/arm/mach-orion5x/bridge-regs.h`
Purpose: address macros for Orion CPU bridge/timer/IRQ/reset registers. Integration role: shared low-level register map consumed by common, IRQ, timer, power-off, and watchdog code. Risks/study: pure ABI header; offsets must match silicon exactly.

## `sources/bpf-next/arch/arm/mach-orion5x/common.c`
Purpose: shared Orion5x platform bring-up: IO mapping, fixed TCLK registration, EHCI/Ethernet/I2C/SATA/SPI/UART/XOR/CESA/watchdog helpers, MBUS init, timer init, SoC identification, restart, and ATAG memory fixup. Important symbols include `orion5x_map_io()`, `orion5x_init_early()`, `orion5x_setup_wins()`, `orion5x_init()`, `orion5x_restart()`, and `tag_fixup_mem32()`. Integration role: this is the subtree’s central hardware abstraction layer used by nearly every legacy board file and the DT machine. Risks/study: initialization order is delicate, especially MBUS windows before peripheral registration and variant-dependent crypto/watchdog behavior.

## `sources/bpf-next/arch/arm/mach-orion5x/common.h`
Purpose: exported Orion5x constants, helper prototypes, optional DT-board hooks, PCI interfaces, and simple register bit-set/clear macros. Integration role: umbrella header for board files and common subsystems. Risks/study: `orion5x_setbits/clrbits` are explicitly not preempt-safe.

## `sources/bpf-next/arch/arm/mach-orion5x/dns323-setup.c`
Purpose: full legacy board support for D-Link DNS-323 across A1/B1/C1 hardware revisions. Important symbols cover revision detection (`dns323_identify_rev()` via SoC ID and raw PHY SMI reads), NOR partition map, MAC extraction from flash, multiple LED/button/I2C/power-off configurations, SATA quirks, and the `MACHINE_START` descriptor. Integration role: one of the more complete board files, composing shared Orion init with lots of revision-specific peripheral glue. Risks/study: many raw GPIO/register side effects, duplicated parser helpers, and revision heuristics based on direct PHY access are maintenance-heavy.

## `sources/bpf-next/arch/arm/mach-orion5x/irq.c`
Purpose: Orion5x IRQ controller hookup for legacy non-DT boot. Key symbols are `orion5x_legacy_handle_irq()`, `orion5x_init_irq()`, and the grouped GPIO IRQ array. Integration role: installs the primary IRQ handler, initializes the main interrupt controller, and exposes GPIO 0-31 through gpiolib. Risks/study: simple highest-set-bit dispatch means mask/cause register correctness is essential.

## `sources/bpf-next/arch/arm/mach-orion5x/irqs.h`
Purpose: numeric IRQ definitions for main controller sources and GPIO expansion. Integration role: shared constant header for all Orion board/platform code. Risks/study: numbering is part of machine ABI.

## `sources/bpf-next/arch/arm/mach-orion5x/kurobox_pro-setup.c`
Purpose: legacy setup for Buffalo Kurobox Pro/Linkstation Pro/Live. Important areas are NOR/NAND resources, PCI disable/init, SATA/I2C/UART/XOR bring-up, and a UART1 microcontroller protocol used for power-off (`kurobox_pro_micon*`, `kurobox_pro_power_off`). Integration role: shared init body for two machine descriptors, with board-specific storage mapping and shutdown behavior layered on Orion common code. Risks/study: UART microcontroller protocol is timing/ACK sensitive and board-firmware dependent.

## `sources/bpf-next/arch/arm/mach-orion5x/mpp.c`
Purpose: Orion5x multi-purpose-pin configuration wrapper. It derives a variant mask from PCIe device ID in `orion5x_variant()` and passes board MPP tables to generic `orion_mpp_conf()`. Integration role: validates/applies board pinmux selections from the many setup files. Risks/study: unknown device IDs degrade to an error and zero mask.

## `sources/bpf-next/arch/arm/mach-orion5x/mpp.h`
Purpose: declarative encoding of Orion5x MPP options and per-variant availability. It defines the `MPP(...)` bit-packing macro, variant masks, symbolic pin functions (`GPIO`, `UART`, `SATA_LED`, `NAND`, etc.), and `MPP_MAX`. Integration role: compile-time pinmux vocabulary for all Orion board files. Risks/study: this is effectively a board-configuration DSL; wrong availability bits can silently misconfigure pins.

## `sources/bpf-next/arch/arm/mach-orion5x/mv2120-setup.c`
Purpose: legacy setup for HP Media Vault mv2120/mv5100. Key pieces are NOR partition/device registration, button/LED tables, RTC IRQ hookup, SATA/Ethernet bring-up, GPIO power-off, and the board MPP map. Integration role: standard Orion board composition with modest peripheral glue. Risks/study: several GPIO requests are best-effort; failure only logs and leaves partial functionality.

## `sources/bpf-next/arch/arm/mach-orion5x/net2big-setup.c`
Purpose: legacy setup for LaCie 2Big Network, including NOR flash, Ethernet/I2C/SATA, LED behavior, rocker/button input, and SATA power sequencing through CPLD-facing GPIOs. Important symbols are `net2big_sata_power_init()`, `net2big_gpio_leds_init()`, `net2big_power_off()`, and the MPP/lookup/button tables. Integration role: board file with more custom hardware control than average, especially around disk power and LED blink coordination. Risks/study: GPIOs above normal MPP range are manually marked valid, and storage power-up timing is hardware-specific.

## `sources/bpf-next/arch/arm/mach-orion5x/orion5x.h`
Purpose: master SoC address map, register-base macros, device/revision IDs, and IRQ inclusion for Orion5x. Integration role: foundational header consumed everywhere in this subtree for physical/virtual addresses and revision checks. Risks/study: any offset error propagates widely into MMIO code.

## `sources/bpf-next/arch/arm/mach-orion5x/pci.c`
Purpose: shared PCIe and PCI host-controller implementation for Orion5x. Important symbols include `orion5x_pcie_id()`, config-space access paths with spinlocks, PCIe WA read method for 5181/5182, `orion5x_setup_pci_wins()`, local-bus numbering helpers, `orion5x_pci_sys_setup()/scan_bus()`, `orion5x_pci_map_irq()`, and the root-complex class fixup. Integration role: core enumeration/resource/window setup used by all PCI-capable Orion boards. Risks/study: lots of bus-numbering and window-programming state is implicit; WA mode only supports first 256 bytes of config space.

## `sources/bpf-next/arch/arm/mach-orion5x/terastation_pro2-setup.c`
Purpose: legacy setup for Buffalo Terastation Pro II/Live. Key areas are NOR registration, PCI GPIO IRQ routing, RTC hookup, and UART1 microcontroller shutdown protocol (`tsp2_micon*`, `tsp2_power_off`). Integration role: close cousin of Kurobox-style bring-up, using shared Orion init with a board-specific power controller. Risks/study: same UART-protocol fragility as Kurobox, plus PCI device assumptions hard-coded to one slot IRQ.

## `sources/bpf-next/arch/arm/mach-orion5x/ts209-setup.c`
Purpose: legacy setup for QNAP TS-109/TS-209. Important pieces are NOR partition layout, PCI GPIO IRQ routing, button and RTC registration, SATA/Ethernet/UART init, MAC extraction via shared `tsx09` helper, and power-off via `qnap_tsx09_power_off`. Integration role: standard Orion board file that also depends on external `tsx09-common` code not shown. Risks/study: several behaviors, especially MAC/power-off, are delegated to unavailable shared helpers.

## `sources/bpf-next/arch/arm/mach-orion5x/ts409-setup.c`
Purpose: legacy setup for QNAP TS-409 with NOR flash, GPIO LED/button registration, RTC hookup, Ethernet/UART init, and shared `tsx09` MAC/power-off helpers. Integration role: similar to TS209 but no legacy PCI use and with multiple HDD status LEDs. Risks/study: again depends on unseen `tsx09-common`; GPIO-led polarity is board-specific and easy to regress.

## `sources/bpf-next/arch/arm/mach-orion5x/ts78xx-fpga.h`
Purpose: small header defining TS-78xx FPGA IDs and capability descriptors. Important symbols are `FPGAID()`, enum revisions, `struct fpga_device`, `struct fpga_devices`, and `struct ts78xx_fpga_data`. Integration role: type/constant support for TS-78xx code not shown here. Risks/study: pure schema/header, but the ID namespace is explicitly externally curated.
