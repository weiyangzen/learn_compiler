## `sources/bpf-next/arch/arm/mach-orion5x/ts78xx-setup.c`
Purpose: legacy TS-78xx board file for Orion5x; it maps FPGA registers, initializes core Orion peripherals, and conditionally exposes FPGA-backed RTC, NAND, and RNG devices. Key symbols/config: `TS78XX_FPGA_REGS_*`, `ts78xx_fpga`, `ts78xx_ts_nand_*` buffer/control hooks, `ts78xx_fpga_supports()`, `ts78xx_fpga_attr`, and `ts78xx_mpp_modes`; `MACHINE_START(TS78XX, ...)` is the boot integration point. Dependencies/integration: relies on `orion5x_*` init helpers, platform-device registration, NAND/MTD platform data, and FPGA revision constants from `ts78xx-fpga.h`; sysfs entry is created under `firmware_kobj`. Risks/study notes: sysfs `store` returns `n` even when load/unload fails, so userspace may not see an error; device add/del assumes hot-unplug is safe for consumers; NAND control mixes virtual control and physical data windows intentionally, so address usage must be tracked carefully.

## `sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.c`
Purpose: shared support for QNAP TS-x09 Orion boards, mainly power-off sequencing and MAC-address discovery. Key symbols/config: `qnap_tsx09_power_off()` reprograms UART1 to `19200 8n1` and sends `'A'` to a PIC; `qnap_tsx09_eth_data` defaults PHY address to 8; `qnap_tsx09_find_mac_addr()` scans flash pages for a plain-text `xx:xx:xx:xx:xx:xx\n` string. Dependencies/integration: uses `orion5x_tclk`, UART register definitions from `serial_reg.h`, and `ioremap/iounmap`; found MAC bytes are copied into exported Ethernet platform data for board files to reuse. Risks/study notes: MAC search is a heuristic byte scan over mapped NOR pages, not filesystem-aware despite the comment about ext2; it only accepts exact newline-terminated uppercase/lowercase hex format.

## `sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.h`
Purpose: small shared interface for TS-x09 board files. Key symbols/config: exports `qnap_tsx09_power_off()`, `qnap_tsx09_find_mac_addr()`, and `qnap_tsx09_eth_data`. Dependencies/integration: consumers include this header to reuse common UART power-off logic and Ethernet platform data. Risks/study notes: the ABI surface is tiny; correctness depends on callers providing the flash window to `qnap_tsx09_find_mac_addr()` before registering Ethernet.

## `sources/bpf-next/arch/arm/mach-pxa/Kconfig`
Purpose: Kconfig entrypoint for legacy PXA2xx/PXA3xx ARM machine support. Key symbols/config: `ARCH_PXA` selects common clock/GPIO/platform layers; DT-only configs are `MACH_PXA25X_DT`, `MACH_PXA27X_DT`, `MACH_PXA3XX_DT`; legacy ATAGS board support includes `ARCH_GUMSTIX`, Sharp Zaurus options, and CPU family selectors `PXA25x`, `PXA27x`, `PXA3xx`, `CPU_PXA300/310/320`. Dependencies/integration: this file gates which board files and SoC objects the `Makefile` later links. Risks/study notes: build behavior differs sharply between DT and ATAGS paths; board-file ordering is explicitly tied to `Makefile` order.

## `sources/bpf-next/arch/arm/mach-pxa/Makefile`
Purpose: build graph for mach-pxa objects. Key symbols/config: common objects are always linked first (`devices.o generic.o irq.o reset.o`), then PM objects under `CONFIG_PM`, then SoC-family objects keyed by `CONFIG_PXA25x/27x/3xx`, DT object `pxa-dt.o`, and legacy board files such as `gumstix.o`, `am200epd.o`, `am300epd.o`, `spitz.o`. Dependencies/integration: comment notes board order must match `Kconfig`, which matters for legacy machine registration and initcall expectations. Risks/study notes: this file documents layering: common code precedes board-specific code, which several comments in source rely on.

## `sources/bpf-next/arch/arm/mach-pxa/addr-map.h`
Purpose: canonical physical/virtual address map for PXA chip-select regions and major MMIO windows. Key symbols/config: `PXA_CS*`, `PERIPH_*`, `SMEMC_*`, `DMEMC_*`, `NAND_*`, `IMEMC_*`; note separate `PXA300_CS*` and `PXA3xx_CS*` definitions. Dependencies/integration: used by map-io code and low-level drivers to set up static mappings consistently. Risks/study notes: virtual windows are fixed legacy mappings, so mixing them with raw physical addresses incorrectly is an easy porting bug.

## `sources/bpf-next/arch/arm/mach-pxa/am200epd.c`
Purpose: board driver for the AM200 EPD kit using `metronomefb` on Gumstix/PXA. Key symbols/config: panel selection via module param `panel_type`, framebuffer modes in `am200_fb_mode_*`, GPIO setup in `am200_init_gpio_regs()`, framebuffer-sharing notifier `am200_fb_notif`, and `am200_board` callbacks consumed by `metronomefb`. Dependencies/integration: depends on PXA MFP configuration, generic framebuffer registration, GPIO IRQ on `RDY_GPIO_PIN`, and a platform device named `"metronomefb"`; `am200_presetup_fb()` abuses `pxa_set_fb_info()` to reserve larger video memory. Risks/study notes: the fb notifier hack is explicitly called “terrible”; `am200_fb_info.modes` is mutated in place to over-allocate memory, so callers must understand that apparent mode geometry is intentionally distorted before the PXA FB driver is registered.

## `sources/bpf-next/arch/arm/mach-pxa/am300epd.c`
Purpose: board driver for the AM300 EPD kit using `broadsheetfb`. Key symbols/config: module param `panel_type`, `am300_pin_config`, GPIO control lines plus 16-bit HDB bus, `am300_get_hdb()/set_hdb()`, `am300_set_ctl()`, and `am300_board` callback table. Dependencies/integration: configures many GPIOs through `pxa2xx_mfp_config()`, requests `"broadsheetfb"` as a module, and registers a `platform_device` that passes board callbacks to the generic framebuffer driver. Risks/study notes: GPIO bus naming uses `sprintf(dbname, "DB%d", i)` where `i` is the GPIO number, not bit index; error recovery has two-stage GPIO cleanup and should be read carefully; the wait path is polling/waitqueue based with a TODO about recovery.

## `sources/bpf-next/arch/arm/mach-pxa/devices.c`
Purpose: central registry of legacy PXA platform devices and helper registration functions. Key symbols/config: `pxa_register_device()`, resource tables and `platform_device` instances for MCI, UDC, framebuffer, UARTs, I2C/I2S, RTC, PWM, SSP, OHCI, GPIO, DMA, and watchdog registration via `pxa_register_wdt()`. Dependencies/integration: board files call helpers like `pxa_set_mci_info()`, `pxa_set_fb_info()`, `pxa_set_*uart_info()`, `pxa_set_ohci_info()`; SoC init code adds the device arrays conditionally by CPU family. Risks/study notes: most addresses/IRQs are hard-coded legacy board-file data; `pxa_set_hwuart_info()` silently ignores non-PXA255 hardware; this file is the key map between logical device names and the platform buses older drivers expect.

## `sources/bpf-next/arch/arm/mach-pxa/devices.h`
Purpose: declarations for platform devices and registration helpers exported by `devices.c` and companion SoC files. Key symbols/config: `PDMA_FILTER_PARAM()` helper for DMA slave maps; externs for family-specific device objects and helper functions such as `pxa_register_device()` and `pxa2xx_set_dmac_info()`. Dependencies/integration: included by board/SoC files to register or reference shared device instances. Risks/study notes: many externs are defined outside this prompt subset, so this header is also a map of expected cross-file linkage.

## `sources/bpf-next/arch/arm/mach-pxa/generic.c`
Purpose: common non-DT PXA machine support for reset status clearing, timer/clocks init, SMEMC helpers, and base MMIO mapping. Key symbols/config: `clear_reset_status()`, `pxa_timer_init()`, `pxa_smemc_set_pcmcia_timing()`, `pxa_smemc_set_pcmcia_socket()`, `pxa_smemc_get_mdrefr()`, and `common_io_desc` mapping `PERIPH_*`. Dependencies/integration: called by variant map-io and machine descriptors; uses family-specific clock init helpers and low-level MMIO macros. Risks/study notes: timer init branches on runtime CPU detection and uses fixed physical addresses; this file provides the shared mapping all register macros assume.

## `sources/bpf-next/arch/arm/mach-pxa/generic.h`
Purpose: common prototypes and convenience macros for mach-pxa. Key symbols/config: mapping/timer prototypes, `ARRAY_AND_SIZE`, IRQ handler aliases (`pxa25x_handle_irq`, etc.), restart/reset declarations, and syscore externs. Dependencies/integration: included broadly across PXA SoC and board files to hide family differences. Risks/study notes: the `pxa2xx_clear_reset_status()` inline stub disappears on non-PXA2xx builds, so callers rely on preprocessor family selection.

## `sources/bpf-next/arch/arm/mach-pxa/gumstix.c`
Purpose: legacy Gumstix machine file that wires flash, MMC, USB gadget VBUS glue, Bluetooth reset, UARTs, and optional EPD expansion boards. Key symbols/config: MTD partitions in `gumstix_partitions`, `gumstix_mmc_init()`, `gumstix_udc_init()` via `"gpio-vbus"`, Bluetooth 32kHz bring-up in `gumstix_setup_bt_clock()`, weak hooks `am200_init()/am300_init()`, and `MACHINE_START(GUMSTIX, ...)`. Dependencies/integration: depends on `pxa25x_*` machine plumbing, `pxa_set_*` device helpers, GPIO software node data, and optional configs like `CONFIG_MMC_PXA`, `CONFIG_USB_PXA25X`, `CONFIG_BT`. Risks/study notes: expansion board init is unconditional and detection-free; Bluetooth clock handling assumes buggy older bootloaders are common; USB gadget glue is modelled as a separate platform device rather than board-specific UDC pdata.

## `sources/bpf-next/arch/arm/mach-pxa/gumstix.h`
Purpose: board-local GPIO/IRQ definitions for Gumstix peripherals and expansion hooks. Key symbols/config: reset, USB detect/pullup, SD/MMC detect, Ethernet reset/IRQ lines, CF slot GPIOs/IRQs, and externs for `am200_init()`/`am300_init()`. Dependencies/integration: consumed by `gumstix.c` and expansion drivers to share pin numbers and IRQ translations. Risks/study notes: many macros encode both GPIO numbers and mode assumptions; this header is effectively the board wiring contract.

## `sources/bpf-next/arch/arm/mach-pxa/irq.c`
Purpose: core PXA interrupt-controller implementation for both legacy board files and DT-based boot. Key symbols/config: register offsets `ICIP/ICMR/...`, mask/unmask helpers, handlers `icip_handle_irq()` and `ichp_handle_irq()`, IRQ-domain setup, suspend/resume save state, and DT entry `pxa_dt_irq_init()`. Dependencies/integration: uses `io_p2v(0x40d00000)` for legacy mapping, `irq_domain_create_legacy()`, and family-specific wake callbacks supplied by SoC code. Risks/study notes: `pxa_init_irq_common()` is called with `node == NULL` from legacy `pxa_init_irq()`, so understanding how `irq_domain_create_legacy(of_fwnode_handle(node), ...)` behaves in that case matters; save/restore of IPR is conditional on CPUs with priority registers.

## `sources/bpf-next/arch/arm/mach-pxa/irqs.h`
Purpose: canonical IRQ-number layout for PXA SoCs plus GPIO IRQ translation. Key symbols/config: `PXA_IRQ(x)`, specific IRQ assignments for SSP/UART/MMC/RTC/etc., `PXA_GPIO_IRQ_BASE`, `PXA_GPIO_TO_IRQ(x)`, and `PXA_NR_IRQS`. Dependencies/integration: nearly every PXA board/SoC file uses these macros for resources and wakeup logic. Risks/study notes: some numeric slots are reused by different SoC variants (`IRQ_MSL` vs `IRQ_SSP3`, etc.), so code must be family-aware.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa25x.h`
Purpose: PXA25x-specific pinmux macro catalog. Key symbols/config: `GPIO*_GPIO` defaults plus alternate-function macros for clocks, chip selects, PCMCIA, UARTs, FICP, PWM, AC97, I2S, SSP, MMC, and LCD; grouped helpers like `GPIOxx_LCD_TFT_16BPP`. Dependencies/integration: callers pass these encoded constants to `pxa2xx_mfp_config()`. Risks/study notes: this is declarative data, but collisions are easy because many pins offer multiple incompatible roles; low-power state is encoded in the macro for outputs.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa27x.h`
Purpose: PXA27x-specific pinmux macro catalog, much larger than PXA25x because of added peripherals and alternate routes. Key symbols/config: GPIO defaults, clock/I2C/UART/BTUART/AC97/I2S/SSP/LCD/keypad/USB/QCI/MSL/MMC mappings, plus helpers like `GPIOxx_LCD_TFT_16BPP` and AC97 warm-reset workaround macros. Dependencies/integration: used by board files and `pxa27x_configure_ac97reset()` to drive the `pxa2xx_mfp` runtime layer. Risks/study notes: comments call out special bidirectional pins and Power I2C override behavior; several signals have multiple legal mux options, so board code must choose consistently.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.c`
Purpose: runtime pinmux/low-power/wakeup implementation for PXA2xx GPIO/MFP state. Key symbols/config: `gpio_desc[]`, `pxa2xx_mfp_config()`, `pxa2xx_mfp_set_lpm()`, `gpio_set_wake()`, family-specific init helpers `pxa25x_mfp_init()` and `pxa27x_mfp_init()`, keypad wake handling, and PM syscore suspend/resume save/restore. Dependencies/integration: programs GAFR/GPDR/PGSR/PWER/PKWR registers from encoded macros in `mfp-pxa25x.h`/`mfp-pxa27x.h`; registered as `postcore_initcall`. Risks/study notes: low-power direction and wake capability are validated dynamically and can warn at runtime; `MFP_LPM_KEEP_OUTPUT` handling modifies suspend state based on live GPIO level, which is subtle and easy to miss.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa2xx.h`
Purpose: shared encoding layer for PXA2xx pin configuration values. Key symbols/config: extra bits `MFP_DIR_*`, `MFP_LPM_CAN_WAKEUP`, `MFP_LPM_KEEP_OUTPUT`, wakeup helpers, and constructors `MFP_CFG_IN()`/`MFP_CFG_OUT()` plus GPIO default macros. Dependencies/integration: board/SoC code uses these constants; `mfp-pxa2xx.c` interprets the bit layout. Risks/study notes: unlike PXA3xx, only a subset of generic `mfp.h` bits are honored; output configs are required to specify an LPM state.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa300.h`
Purpose: PXA300/PXA310-specific MFP macro catalog. Key symbols/config: variant GPIO defaults, chip-select, AC97, I2C, QCI, keypad, LCD/mini-LCD, MMC1/2/3, SSP1-4, UART1-3, USB host/P2/P3/UTMI/ULPI, PWM, CIR, and miscellaneous signal mappings. Dependencies/integration: used by PXA300/PXA310 board/SoC code together with the generic `mfp-pxa3xx` runtime. Risks/study notes: many macros are `#ifdef CONFIG_CPU_PXA300` or `CONFIG_CPU_PXA310`, so availability depends on exact CPU selection rather than broad PXA3xx support.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa320.h`
Purpose: PXA320-specific MFP macro catalog. Key symbols/config: GPIO defaults, chip-select, AC97, I2C, QCI, keypad, LCD/mini-LCD, MMC1/2, one-wire, SSP1-4, UART1-3, USB 2.0 UTMI, USB host/P2/P3, PWM, and various misc signal mappings. Dependencies/integration: consumed by PXA320 code through the common PXA3xx MFP framework. Risks/study notes: many signals share pins with radically different peripheral roles; this header is large enough that board-specific pin audits matter.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.c`
Purpose: PM syscore glue for the generic PXA3xx MFP framework. Key symbols/config: `pxa3xx_mfp_suspend()` calls `mfp_config_lpm()`, `pxa3xx_mfp_resume()` restores run-time config and clears `ASCR_RDH` while preserving write-1-to-clear DxS bits, `pxa3xx_mfp_syscore` exports these hooks. Dependencies/integration: depends on generic `linux/soc/pxa/mfp.h` runtime plus PXA3xx power-status registers. Risks/study notes: comments acknowledge suspend policy is coarse; it does not distinguish between different low-power states.

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.h`
Purpose: shared PXA3xx MFP front-end and default GPIO macro table. Key symbols/config: `MFPR_BASE`, hundreds of `GPIO*_GPIO` defaults, and thin wrappers `pxa3xx_mfp_read()`, `pxa3xx_mfp_write()`, `pxa3xx_mfp_config()` over the generic `mfp` core. Dependencies/integration: family-specific macro headers (`mfp-pxa300.h`, `mfp-pxa320.h`) build on this base; SoC init code supplies MFPR address maps. Risks/study notes: this layer is intentionally thin; real behavior comes from the generic `linux/soc/pxa/mfp.h` implementation and SoC-specific address-map setup.

## `sources/bpf-next/arch/arm/mach-pxa/mfp.h`
Purpose: compatibility wrapper exposing the generic PXA MFP API under the mach-pxa include path. Key symbols/config: only includes `<linux/soc/pxa/mfp.h>`. Dependencies/integration: lets older mach-pxa code include a local header while using the common subsystem definition. Risks/study notes: no logic here; it exists to stabilize include paths.

## `sources/bpf-next/arch/arm/mach-pxa/pm.c`
Purpose: generic platform suspend front-end for PXA CPUs. Key symbols/config: global function table pointer `pxa_cpu_pm_fns`, `pxa_pm_enter()` checksum/save/restore flow, `pxa_pm_prepare()/finish()`, and `pxa_pm_ops` registered at `device_initcall`. Dependencies/integration: SoC files install `pxa_cpu_pm_fns`; architecture suspend path calls into this file through `suspend_set_ops()`. Risks/study notes: resume checksum failure hard-loops by re-entering low power forever; standby skips save/restore entirely by design.

## `sources/bpf-next/arch/arm/mach-pxa/pm.h`
Purpose: interface contract for SoC-specific suspend backends. Key symbols/config: `struct pxa_cpu_pm_fns`, low-level resume stubs like `pxa25x_finish_suspend`, `pxa27x_finish_suspend`, `pxa3xx_finish_suspend`, and generic PM entry helpers. Dependencies/integration: included by SoC suspend code and the generic PM layer. Risks/study notes: save/restore buffer sizing is driven entirely by `save_count`, so mismatches across implementations would be fatal.

## `sources/bpf-next/arch/arm/mach-pxa/pxa-dt.c`
Purpose: minimal DT machine descriptors for PXA25x/PXA27x/PXA3xx. Key symbols/config: `DT_MACHINE_START()` entries with `dt_compat` tables for `"marvell,pxa250"`, `"marvell,pxa270"`, and `"marvell,pxa300"/"pxa310"/"pxa320"`, plus `map_io` and `restart` hooks. Dependencies/integration: compiled when DT support Kconfig options are enabled; hands machine selection to the ARM DT boot path. Risks/study notes: no device registration here; DT systems depend on other drivers and irq/chip init paths.

## `sources/bpf-next/arch/arm/mach-pxa/pxa-regs.h`
Purpose: low-level register access/mapping primitives for PXA. Key symbols/config: `UNCACHED_PHYS_0` reservation, `io_v2p()`, `io_p2v()`, and register macros `__REG`, `__REG2`, `__PREG`. Dependencies/integration: almost every register header in this subset builds on these macros. Risks/study notes: `io_p2v()`/`io_v2p()` encode the legacy fixed MMIO mapping scheme; indexed access must use `__REG2` to avoid double translation.

## `sources/bpf-next/arch/arm/mach-pxa/pxa25x.c`
Purpose: PXA25x SoC bring-up, IRQ/wakeup policy, PM backend, map-io, DMA slave mapping, and legacy device registration. Key symbols/config: `pxa25x_cpu_pm_fns`, `pxa25x_set_wake()`, `pxa25x_init_irq()`, `pxa25x_map_io()`, `pxa25x_devices[]`, and `pxa25x_dma_pdata`; DT irq hookup is via `IRQCHIP_DECLARE`. Dependencies/integration: ties together `devices.c`, `irq.c`, `mfp-pxa2xx.c`, watchdog registration, and non-DT platform-device creation in a `postcore_initcall`. Risks/study notes: wake support is narrow (GPIO0-15 plus RTC alarm); map-io depends on SMEMC base macros defined elsewhere; device registration is skipped entirely once DT is populated.

## `sources/bpf-next/arch/arm/mach-pxa/pxa25x.h`
Purpose: convenience umbrella header for PXA25x code. Key symbols/config: pulls in `addr-map.h`, `pxa2xx-regs.h`, `mfp-pxa25x.h`, and `irqs.h`. Dependencies/integration: used by board/SoC code to collect the common register and pin definitions for this family. Risks/study notes: no logic; its role is organization.

## `sources/bpf-next/arch/arm/mach-pxa/pxa27x-udc.h`
Purpose: register/bitfield definition header for the PXA27x USB Device Controller. Key symbols/config: `UDCCR`, `UDCICR*`, `UDCISR*`, `UDCCSR*`, endpoint byte-count/data/config registers, `UP2OCR/UP3OCR`, and many endpoint control bit masks. Dependencies/integration: low-level UDC driver code can use these macros against the fixed MMIO mapping from `pxa-regs.h`. Risks/study notes: this header is effectively hardware ABI documentation; duplicate defines like `UDC_INT_FIFOERROR` and `UDC_INT_PACKETCMP` appear twice.

## `sources/bpf-next/arch/arm/mach-pxa/pxa27x.c`
Purpose: PXA27x SoC support covering PM, IRQ/wakeup, AC97 reset workaround, map-io, power-I2C registration, DMA maps, and legacy device creation. Key symbols/config: `pxa27x_clear_otgph()`, `pxa27x_configure_ac97reset()`, `pxa27x_cpu_pm_fns`, `pxa27x_set_wake()`, `pxa27x_set_i2c_power_info()`, `devices[]`, and `pxa27x_dma_pdata`. Dependencies/integration: layers on `irq.c`, `mfp-pxa2xx`, UDC/OHCI/ASoC platform devices, and PM suspend assembly stubs; initialized at `postcore_initcall`. Risks/study notes: suspend code explicitly preserves/restores `acc0` when `IWMMXT` is absent; wake policy includes keypad and USB special cases; enabling power I2C temporarily disables local IRQs to set `PCFR_PI2CEN`.

## `sources/bpf-next/arch/arm/mach-pxa/pxa27x.h`
Purpose: PXA27x umbrella header plus arbiter register definitions. Key symbols/config: includes common family headers and defines `ARB_CNTRL` plus parking/lock bits. Dependencies/integration: used by PXA27x-specific code needing both base register sets and arbiter control. Risks/study notes: only a few extra registers are exposed here beyond the include bundle.

## `sources/bpf-next/arch/arm/mach-pxa/pxa2xx-regs.h`
Purpose: register and bitfield definitions for PXA2xx power manager, reset controller, clock block, and related low-level state. Key symbols/config: `PMCR/PSSR/PSPR/PWER/...`, wakeup bits, `PCFR_*`, `RCSR_*`, `CCCR/CCSR/CKEN/OSCC`, and `PWRMODE_*`. Dependencies/integration: used heavily by PM, reset, pinmux, and board power-control code. Risks/study notes: this file mixes MMIO register macros with semantic bit definitions; some comments note incomplete understanding (`PCMD_SQC` FIXME).

## `sources/bpf-next/arch/arm/mach-pxa/pxa2xx.c`
Purpose: small PXA2xx-common helpers outside the family-specific SoC files. Key symbols/config: `pxa2xx_clear_reset_status()` writes `RCSR`, and `pxa2xx_smemc_get_sdram_rows()` derives SDRAM row count from `MDCNFG` using `drac0/drac2`. Dependencies/integration: reset code and SMEMC consumers can call these helpers independent of exact PXA2xx subtype. Risks/study notes: `sdram_rows` is cached after first read; correctness depends on `MDCNFG` fields and enabled-bank bits.

## `sources/bpf-next/arch/arm/mach-pxa/pxa300.c`
Purpose: PXA300/PXA310 MFPR address-map initialization. Key symbols/config: `pxa300_mfp_addr_map[]`, `pxa310_mfp_addr_map[]`, and `pxa300_init()` calling `mfp_init_base()` plus `mfp_init_addr()`. Dependencies/integration: feeds the generic PXA3xx MFP runtime with the physical register layout for these SoCs; runs at `core_initcall`. Risks/study notes: variant override table only applies on PXA310, so pin definitions/macros alone are not enough without this address-map stage.

## `sources/bpf-next/arch/arm/mach-pxa/pxa300.h`
Purpose: umbrella header for PXA300/PXA310. Key symbols/config: includes `pxa3xx.h` and `mfp-pxa300.h`. Dependencies/integration: used by code that wants both common PXA3xx registers and PXA300-family pin macros. Risks/study notes: organizational only.

## `sources/bpf-next/arch/arm/mach-pxa/pxa320.c`
Purpose: PXA320 MFPR address-map initialization. Key symbols/config: large `pxa320_mfp_addr_map[]` covering GPIO ranges and NAND/data-flash related pins, with `pxa320_init()` wiring it into the generic MFP core. Dependencies/integration: complements `mfp-pxa320.h`; required before PXA320 MFP config macros can address the correct registers. Risks/study notes: no variant branching here beyond `cpu_is_pxa320()`; address-map correctness is critical because all MFP operations depend on it.

## `sources/bpf-next/arch/arm/mach-pxa/pxa320.h`
Purpose: umbrella header for PXA320. Key symbols/config: includes `pxa3xx.h` and `mfp-pxa320.h`. Dependencies/integration: consolidates family register and pin definitions for PXA320 code. Risks/study notes: no executable logic.

## `sources/bpf-next/arch/arm/mach-pxa/pxa3xx-regs.h`
Purpose: register and bit definitions specific to PXA3xx power/clock domains. Key symbols/config: MPMU registers (`PMCR`, `PWER`, `PCMD`), slave PMU (`ASCR`, `ARSR`, `AD*ER/SR`, `AD*R`), wake-source bitmasks `ADXER_*`, power-mode values, and application clock registers `ACCR/CKENA/B/C`. Dependencies/integration: used by PXA3xx PM, reset, and MFP resume code. Risks/study notes: many wakeup bits correspond to muxed peripherals rather than raw IRQs, which explains the translation logic in `pxa3xx.c`.

## `sources/bpf-next/arch/arm/mach-pxa/pxa3xx.c`
Purpose: main PXA3xx SoC support for PM, external wakeup IRQs, map-io, NAND arbitration fixup, and base init. Key symbols/config: `wakeup_src`, standby/suspend helpers using SRAM and `cpu_suspend()`, `pxa3xx_set_wake()`, external wake IRQ chip `pxa_ext_wakeup_chip`, `pxa3xx_io_desc`, and `pxa3xx_init()` disabling `NDCR_ND_ARB_EN`. Dependencies/integration: relies on `pm_enter_standby_*` assembly blobs, MFP syscore, `irq.c` DT init, wakeup registers in `pxa3xx-regs.h`, and common restart/watchdog infrastructure. Risks/study notes: suspend refuses to proceed with no configured wake sources; resume flow assumes boot ROM/OBM semantics and writes a resume address into SDRAM at `0xc0000000`; external wake IRQs are layered on top of the core PXA IRQ controller.

## `sources/bpf-next/arch/arm/mach-pxa/pxa3xx.h`
Purpose: umbrella header for generic PXA3xx code. Key symbols/config: includes `addr-map.h`, `pxa3xx-regs.h`, and `irqs.h`. Dependencies/integration: shared by PXA300/PXA320 and common PXA3xx source files. Risks/study notes: contains a trailing tab after include guard name in the prompt, but no logic impact.

## `sources/bpf-next/arch/arm/mach-pxa/regs-ost.h`
Purpose: OS timer/watchdog register definitions. Key symbols/config: `OST_PHYS`, `OST_LEN`, match registers `OSMR*`, counter `OSCR`, status `OSSR`, watchdog enable `OWER`, interrupt enable `OIER`, and related bit masks. Dependencies/integration: used by timer init and `reset.c` watchdog-triggered hard reset path. Risks/study notes: these are raw MMIO aliases via `io_p2v()`, so correct mapping from `generic.c` is assumed.

## `sources/bpf-next/arch/arm/mach-pxa/regs-rtc.h`
Purpose: RTC register and bit definitions for PXA. Key symbols/config: `RCNR`, `RTAR`, `RTSR`, `RTTR`, `PIAR`, and interrupt/alarm bits like `RTSR_ALE`, `RTSR_HZE`, `RTSR_AL`. Dependencies/integration: consumed by RTC drivers or board code needing direct RTC control. Risks/study notes: no behavior here, just the hardware contract.

## `sources/bpf-next/arch/arm/mach-pxa/reset.c`
Purpose: restart/reset implementation for mach-pxa, supporting soft restart, GPIO-driven reset, and watchdog-based hard reset. Key symbols/config: `init_gpio_reset()`, `do_gpio_reset()`, `do_hw_reset()`, `reset_gpio`, and `pxa_restart()`. Dependencies/integration: uses GPIO APIs, OS timer watchdog registers, `clear_reset_status()`, and `soft_restart()`; machine descriptors point `.restart` at `pxa_restart`. Risks/study notes: GPIO reset path intentionally falls back to watchdog reset if the platform does not reboot; hard reset loops forever writing `MDREFR_SLFRSH` to avoid a known PXA270 SDRAM hang during watchdog reset.

## `sources/bpf-next/arch/arm/mach-pxa/reset.h`
Purpose: exported reset-status bits and reset helper declarations. Key symbols/config: `RESET_STATUS_*`, `RESET_STATUS_ALL`, plus prototypes for `clear_reset_status()`, `pxa_register_wdt()`, and `init_gpio_reset()`. Dependencies/integration: used by SoC init and restart code to normalize reset-cause handling. Risks/study notes: the status bit meanings are abstracted from `RCSR` on PXA2xx and `ARSR` on PXA3xx via `clear_reset_status()`.
