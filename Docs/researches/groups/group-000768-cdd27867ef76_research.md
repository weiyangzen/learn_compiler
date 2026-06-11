## `sources/bpf-next/arch/mips/ath79/common.c`
Purpose: ath79 SoC-common low-level helpers for DDR controller init/flush, PCI DDR windows, reset-register writes, and exported frequency/base globals (`ath79_cpu_freq`, `ath79_ahb_freq`, `ath79_ddr_freq`, `ath79_reset_base`). Dependencies: SoC ID helpers and register macros from `asm/mach-ath79/*`, `ioremap`, raw MMIO, spinlocks. Integration: used early by platform setup and other arch drivers that need reset or DDR maintenance. Risks/study notes: hardcoded per-SoC register selection and offset differences; `BUG()`/`BUG_ON()` on unsupported states; `ath79_ddr_wb_flush()` busy-waits and assumes init already ran.

## `sources/bpf-next/arch/mips/ath79/common.h`
Purpose: tiny shared header for ath79 common setup. Important items: memory bounds (`ATH79_MEM_SIZE_MIN/MAX`) and `ath79_ddr_ctrl_init()` prototype. Integration: included by early boot/setup code to keep memory detection and DDR init aligned. Risk/study note: this file exposes only a small slice of the real ath79 interface, so most behavior lives in arch headers not shown here.

## `sources/bpf-next/arch/mips/ath79/early_printk.c`
Purpose: pre-console UART output for ath79 boot/debug. Important symbols: `_prom_putchar`, SoC-specific backends `prom_putchar_ar71xx()`/`prom_putchar_ar933x()`, `prom_enable_uart()`, lazy init in `prom_putchar()`. Dependencies: KSEG1 uncached MMIO access, UART register headers, SoC revision IDs. Integration: reused by early boot and by compressed zboot via `uart-ath79.c`. Risks/study notes: pure polling loops can hang on bad hardware config; AR934x path has a `TODO` in GPIO enable handling; unknown SoCs silently fall back to dummy output.

## `sources/bpf-next/arch/mips/ath79/prom.c`
Purpose: PROM/firmware handoff for command line and initrd discovery. Important symbols: `prom_init()`, `fw_init_cmdline()`, optional `initrd_start/initrd_end` population from firmware environment. Dependencies: MIPS firmware API (`fw_getenvl`), `KSEG0ADDR`, initrd config guard. Integration: runs very early before full platform setup. Risks/study notes: trusts firmware-provided addresses/sizes; no validation beyond nonzero start.

## `sources/bpf-next/arch/mips/ath79/setup.c`
Purpose: main ath79 machine setup: SoC detection, memory setup, DT handoff, clock/time init, halt handler, IRQ init. Important symbols: `ath79_detect_sys_type()`, `plat_mem_setup()`, `plat_time_init()`, global `ath79_soc`/`ath79_soc_rev`, formatted `ath79_sys_type`. Dependencies: reset/PLL MMIO mapping, OF clock APIs, firmware FDT/env access, memory-region detection. Integration: central bootstrap file wiring early arch services. Risks/study notes: SoC detection is register-decoding-heavy with panic on unknown IDs; some variants alias to shared SoC enums (`QCN550X` -> `QCA956X`); setup order matters because later helpers assume mapped reset/PLL bases.

## `sources/bpf-next/arch/mips/bcm47xx/Kconfig`
Purpose: build-time selection between legacy SSB-based and newer BCMA-based BCM47xx support. Important config: `BCM47XX_SSB` vs `BCM47XX_BCMA`, each selecting different CPU ISA/features and bus drivers. Integration: determines major runtime code paths in `setup.c`, `irq.c`, `serial.c`. Risks/study notes: both default `y`, so combined images may support both families; selected CPU features materially affect generated kernel ABI/ISA.

## `sources/bpf-next/arch/mips/bcm47xx/Makefile`
Purpose: object list for BCM47xx arch support. Important config role: always builds IRQ/PROM/serial/setup/time plus board/buttons/leds/workarounds into the arch object. Integration: defines the compilation surface for the BCM47xx machine family. Study note: no conditional object gating here; most feature splits happen inside source via `CONFIG_BCM47XX_SSB/BCMA`.

## `sources/bpf-next/arch/mips/bcm47xx/bcm47xx_private.h`
Purpose: internal declarations and local logging prefix for BCM47xx sources. Important symbols: init prototypes for PROM highmem, buttons, LEDs, bus setup, workarounds. Integration: shared private contract across the BCM47xx arch files. Study note: no data structures here, just internal linkage surface.

## `sources/bpf-next/arch/mips/bcm47xx/board.c`
Purpose: board identification from BCM47xx NVRAM key/value combinations. Important symbols: many static lookup tables keyed by NVRAM fields, `bcm47xx_board_get_nvram()`, cached store `bcm47xx_board`, exported getters. Dependencies: `bcm47xx_nvram_getenv`, `bcm47xx_board.h` enums, string helpers like `strstarts`/`strscpy`. Integration: feeds board-specific LEDs/buttons/workarounds and machine naming. Risks/study notes: detection is order-sensitive and table-driven; there is at least one suspicious condition in `hardware_version` + `boardnum` matching using `!strstarts(...)` that looks unintuitive and worth reviewing carefully.

## `sources/bpf-next/arch/mips/bcm47xx/buttons.c`
Purpose: per-board GPIO key database and registration for BCM47xx devices. Important symbols: many `gpio_keys_button` tables, copy helper `bcm47xx_buttons_copy()`, `bcm47xx_buttons_register()`, static `"gpio-keys"` platform device. Dependencies: board enum from detection layer, GPIO-keys/input framework, dynamic `kmemdup` because source tables are `__initconst`. Integration: called late from `bcm47xx_register_bus_complete()`. Risks/study notes: board coverage is manual and incomplete by design; wrong board detection propagates directly into wrong GPIO semantics.

## `sources/bpf-next/arch/mips/bcm47xx/irq.c`
Purpose: BCM47xx interrupt dispatch and bus-specific IRQ initialization. Important symbols: `plat_irq_dispatch()`, vectored helper generators, `arch_init_irq()`, BCMA timer IRQ rerouting to CPU IRQ7. Dependencies: MIPS CP0 cause/status, CPU IRQ init, BCMA register programming, earlier `bcm47xx_bus_setup()`. Integration: first post-`mm_init` arch callback, deliberately completes bus init before IRQ setup. Risks/study notes: IRQ ordering is explicit and hardware-specific; BCMA compare interrupt offsetting is non-obvious and essential for timer correctness.

## `sources/bpf-next/arch/mips/bcm47xx/leds.c`
Purpose: per-board GPIO LED database and registration. Important symbols: LED descriptor macros, large static `gpio_led` tables, primary/extra pdata, `bcm47xx_leds_register()`. Dependencies: board detection, GPIO LED core, optional default triggers like `"timer"`. Integration: runs during bus-complete init alongside buttons/workarounds. Risks/study notes: some boards require a second LED bank registration (`gpio_led_register_device(0, ...)`); naming/active_low values are all hand-maintained board knowledge.

## `sources/bpf-next/arch/mips/bcm47xx/prom.c`
Purpose: BCM47xx PROM setup, memory sizing by alias probing, early 8250 console, and partial highmem probing for BCMA systems. Important symbols: `prom_init_mem()`, `lowmem`, `bcm47xx_prom_highmem_init()`, `bcm47xx_set_system_type()`. Dependencies: BMIPS CBR caching, SSB chipcommon UART location, memblock, optional BCMA highmem/TLB helpers. Integration: very early boot path before full bus init. Risks/study notes: memory detection is heuristic and intentionally reuses CFE memory; highmem path only warns and does not register extra RAM; alias probing and temporary TLB mapping are fragile areas.

## `sources/bpf-next/arch/mips/bcm47xx/serial.c`
Purpose: instantiate platform `serial8250` ports from either SSB or BCMA discovered serial blocks. Important symbols: `uart8250_data`, `uart8250_init_ssb()`, `uart8250_init_bcma()`, `device_initcall(uart8250_init)`. Dependencies: bus globals in `bcm47xx_bus`, SSB/BCMA serial port descriptors, platform device registration. Integration: late serial driver hookup after bus selection. Risks/study notes: SSB path adds `+2` to IRQs while BCMA does not; port array caps at four usable ports plus terminator.

## `sources/bpf-next/arch/mips/bcm47xx/setup.c`
Purpose: core BCM47xx runtime setup covering bus registration, restart/halt behavior, board detection, machine name, CPU wait workaround, and final bus/board device registration. Important symbols: exported `bcm47xx_bus`/`bcm47xx_bus_type`, `plat_mem_setup()`, `bcm47xx_bus_setup()`, `bcm47xx_register_bus_complete()`. Dependencies: SSB/BCMA host APIs, NVRAM/SPROM helpers, watchdog control, device core. Integration: the central BCM47xx bootstrap hub. Risks/study notes: early `plat_mem_setup()` must avoid allocators, so full BCMA init is deferred; restart/halt semantics are bus-specific; BCMA path allocates a synthetic SoC `struct device` for DMA constraints.

## `sources/bpf-next/arch/mips/bcm47xx/time.c`
Purpose: initialize MIPS high-precision timer frequency from bus clock data plus board-specific overrides. Important symbols: `plat_time_init()`, use of `ssb_cpu_clock()`/`bcma_cpu_clock()`, special cases for chip `0x5354` and ASUS WL520 boards. Integration: feeds `mips_hpt_frequency`. Risks/study notes: timing can fall back to a hardcoded 100 MHz if detection fails; NVRAM `clkfreq` override is very narrow and string-based.

## `sources/bpf-next/arch/mips/bcm47xx/workarounds.c`
Purpose: board-specific one-off fixes, currently USB power enable GPIOs. Important symbols: `bcm47xx_workarounds_enable_usb_power()`, `bcm47xx_workarounds()`. Dependencies: board detection and GPIO request/free. Integration: invoked after board-specific devices are registered. Risks/study notes: assumes requesting GPIO high then freeing leaves the line latched appropriately.

## `sources/bpf-next/arch/mips/bcm63xx/Kconfig`
Purpose: CPU-family selection for BCM63xx with per-SoC ISA/PCI feature wiring. Important config: `BCM63XX_CPU_*` options select BMIPS variants and `HAVE_PCI`; board submenu is sourced afterwards. Integration: build-time gate for most SoC-specific code in this subtree. Study note: board support is layered on top of CPU support, not independent of it.

## `sources/bpf-next/arch/mips/bcm63xx/Makefile`
Purpose: compile list for BCM63xx arch support and board subdirectory. Important config role: `early_printk.o` is conditional on `CONFIG_EARLY_PRINTK`; all device-registration helpers are built in otherwise. Integration: establishes the platform’s arch object set. Study note: this tree embeds many board device stubs directly in arch code rather than DT-only discovery.

## `sources/bpf-next/arch/mips/bcm63xx/boards/Kconfig`
Purpose: board-family choice for BCM63xx. Important config: only `BOARD_BCM963XX` is currently offered and it selects `SSB`. Integration: build-time switch for `boards/board_bcm963xx.c`. Study note: effectively this subtree is a single legacy board database today.

## `sources/bpf-next/arch/mips/bcm63xx/boards/Makefile`
Purpose: build rule for BCM963xx board database. Important config role: `board_bcm963xx.o` is included only for `CONFIG_BOARD_BCM963XX`. Integration: connects board selection Kconfig to code compilation.

## `sources/bpf-next/arch/mips/bcm63xx/boards/board_bcm963xx.c`
Purpose: large legacy board database plus staged board init for BCM963xx systems. Important symbols: many `struct board_info` instances, board lookup array `bcm963xx_boards`, `board_prom_init()`, `board_setup()`, `board_register_devices()`, fallback WLAN `ssb_sprom`. Dependencies: flash/NVRAM parsing, CPU ID, GPIO mode registers, multiple device registration helpers. Integration: chooses board by CFE/NVRAM/HCS name, validates CPU, then registers UART/ENET/SPI/flash/LEDs/etc. Risks/study notes: board match is by first 16 bytes of name; pinmux is set very early to satisfy PCI init timing; unsupported/unknown boards degrade to later panic.

## `sources/bpf-next/arch/mips/bcm63xx/clk.c`
Purpose: BCM63xx custom clock framework implementation and clkdev tables. Important symbols: private `struct clk`, per-block gate setters (`enetx_set`, `enetsw_set`, `spi_set`, etc.), exported `clk_enable/disable/get_rate`, SoC-specific `clk_lookup` tables, `bcm63xx_clk_init()`. Dependencies: PERF clock-control registers, reset helper, clkdev APIs, CPU ID macros. Integration: provides clocks to platform drivers by conventional clock names. Risks/study notes: reference counting is manual and only partially modeled; some clocks cascade into others or trigger resets on enable, so ordering matters beyond simple gating.

## `sources/bpf-next/arch/mips/bcm63xx/cpu.c`
Purpose: detect BCM63xx CPU variant, register base table, IRQ table, clock, and RAM size. Important symbols: exported `bcm63xx_regs_base`, `bcm63xx_irqs`, `bcm63xx_cpu_id`, helpers `detect_cpu_clock()` and `detect_memory_size()`, `bcm63xx_cpu_init()`. Dependencies: BMIPS CPU type/PRID, many SoC register fields, low-level MMIO accessors. Integration: foundational early init used before almost every other BCM63xx file. Risks/study notes: register decoding is SoC/revision specific and panics on unknown IDs; memory sizing formulas depend on chipset-specific SDRAM/MEMC layouts.

## `sources/bpf-next/arch/mips/bcm63xx/cs.c`
Purpose: chip-select programming API for MPI/PCMCIA/flash windows. Important symbols: exported `bcm63xx_set_cs_base()`, `bcm63xx_set_cs_timing()`, `bcm63xx_set_cs_param()`, `bcm63xx_set_cs_status()`. Dependencies: MPI CS base/control register macros, spinlock, power-of-two validation via `roundup_pow_of_two`/`ilog2`. Integration: used by PCMCIA setup and potentially other external bus consumers. Risks/study notes: accepted CS range is hardcoded 0..6; param API explicitly rejects PCMCIA CS lines.

## `sources/bpf-next/arch/mips/bcm63xx/dev-enet.c`
Purpose: platform-device registration for Ethernet MACs, switch, and shared DMA blocks. Important symbols: `bcm63xx_regs_enetdmac`, shared platform device, `bcm63xx_enet_register()`, `bcm63xx_enetsw_register()`. Dependencies: SoC regset/IRQ translation helpers, per-CPU DMA register layouts, platform data structs. Integration: called from board registration after MAC addresses are pulled from NVRAM. Risks/study notes: DMA channel numbering and masks differ on 6345 versus others; internal PHY support is only valid for unit 0; shared DMA device must register first.

## `sources/bpf-next/arch/mips/bcm63xx/dev-flash.c`
Purpose: detect boot flash type and register a legacy `physmap-flash` device for parallel flash only. Important symbols: `bcm63xx_detect_flash_type()`, `bcm63xx_flash_register()`, static `cfe` partition. Dependencies: strap/CS registers, MTD physmap, part probe type `"bcm63xxpart"`. Integration: board registration step for boot flash exposure. Risks/study notes: serial and NAND flash are detected but explicitly unsupported here; resource end for parallel flash is a wide fixed `0x1FFFFFFF`.

## `sources/bpf-next/arch/mips/bcm63xx/dev-hsspi.c`
Purpose: register BCM63xx high-speed SPI controller on supported SoCs. Important symbols: `bcm63xx_hsspi_register()`, static `"bcm63xx-hsspi"` device/resources. Dependencies: regset address/IRQ helpers, CPU ID gating (6328/6362 only). Integration: board registration always calls it, function self-filters by SoC. Study note: this is distinct from the normal SPI controller in `dev-spi.c`.

## `sources/bpf-next/arch/mips/bcm63xx/dev-pcmcia.c`
Purpose: configure PCMCIA chip selects and register the PCMCIA controller device. Important symbols: static resource table, `config_pcmcia_cs()`, `pcmcia_cs[]`, `bcm63xx_pcmcia_register()`. Dependencies: chip-select API from `cs.c`, SoC-specific ready GPIO choice, regset/IRQ helpers. Integration: optional board device path for boards with PCCARD. Risks/study notes: returns `0` (not error) on unsupported SoCs; partial CS programming failures abort registration.

## `sources/bpf-next/arch/mips/bcm63xx/dev-rng.c`
Purpose: register BCM63xx hardware RNG device on BCM6368. Important symbols: `bcm63xx_rng_register()` as `arch_initcall`. Dependencies: regset address helper, platform device core. Integration: unconditional initcall but SoC-gated internally. Study note: very small single-resource wrapper.

## `sources/bpf-next/arch/mips/bcm63xx/dev-spi.c`
Purpose: register the standard BCM63xx SPI controller with SoC-specific driver name and MMIO size. Important symbols: `bcm63xx_spi_register()`, `"bcm6348-spi"` vs `"bcm6358-spi"` naming. Dependencies: CPU ID gating, regset/IRQ helpers. Integration: board registration always invokes it. Risks/study notes: unsupported on 6328/6345; exact bound is chosen by chipset family, so a wrong CPU ID would mis-size resources.

## `sources/bpf-next/arch/mips/bcm63xx/dev-uart.c`
Purpose: register UART0/UART1 platform devices. Important symbols: `bcm63xx_uart_register()`, two static `bcm63xx_uart` devices/resources. Dependencies: regset/IRQ helpers and CPU capability checks. Integration: board registration uses board flags to expose one or both UARTs. Study note: UART1 exists only on 3368/6358/6368 in this code.

## `sources/bpf-next/arch/mips/bcm63xx/dev-usb-usbd.c`
Purpose: register BCM63xx USB device controller and its DMA/IRQ resources. Important symbols: `NUM_MMIO`, `NUM_IRQ`, `bcm63xx_usbd_register()`, `"bcm63xx_udc"` platform device with DMA mask. Dependencies: SoC gating (6328/6368), regset/IRQ helpers, platform data copy via `platform_device_add_data`. Integration: optional board path when `board.has_usbd` is set. Study note: function returns `0` on unsupported SoCs instead of an error.

## `sources/bpf-next/arch/mips/bcm63xx/dev-wdt.c`
Purpose: register watchdog platform device. Important symbols: static `bcm7038_wdt_platform_data` using clock `"periph"`, `bcm63xx_wdt_register()` as `arch_initcall`. Dependencies: regset address helper, platform driver expectation of BCM7038-style data. Integration: always present at initcall time. Study note: watchdog resource sizing is uniform through `RSET_WDT_SIZE`.

## `sources/bpf-next/arch/mips/bcm63xx/early_printk.c`
Purpose: minimal early UART0 output for BCM63xx. Important symbols: `wait_xfered()` polling `UART_IR_TXEMPTY`, `prom_putchar()`. Dependencies: `bcm_uart0_readl/writel` accessors and UART register macros. Integration: early printk path before full serial driver setup. Risks/study notes: tight busy-wait with no timeout.

## `sources/bpf-next/arch/mips/bcm63xx/gpio.c`
Purpose: GPIO chip implementation for BCM63xx with MMIO-backed get/set/direction operations. Important symbols: `bcm63xx_gpio_chip`, cached output shadows `gpio_out_low/high`, `bcm63xx_gpio_init()`. Dependencies: CPU-specific low-output register choice, spinlock, gpiolib. Integration: registered in `bcm63xx_register_devices()` before board devices that request GPIOs. Risks/study notes: `.get` reads output data registers, so this is mainly an output-state view; behavior on true input sampling depends on hardware register semantics not shown here.

## `sources/bpf-next/arch/mips/bcm63xx/irq.c`
Purpose: full BCM63xx interrupt-controller implementation for internal and external IRQs, including cascaded modes and SMP affinity support. Important symbols: generated `BUILD_IPIC_INTERNAL(32/64)` dispatch/mask/unmask helpers, `plat_irq_dispatch()`, `bcm63xx_external_irq_set_type()`, `arch_init_irq()`. Dependencies: CPU-specific PERF IRQ stat/mask/extirq config registers, MIPS CPU IRQ layer, optional SMP affinity logic. Integration: central interrupt topology setup for all BCM63xx machines. Risks/study notes: register layouts vary widely per SoC; cascaded external IRQ handling changes both CPU cause routing and masking semantics; this file is a key place to study if debugging lost interrupts.

## `sources/bpf-next/arch/mips/bcm63xx/nvram.c`
Purpose: BCM963xx NVRAM parser/cache with MAC address allocation helpers. Important symbols: static `nvram`, `bcm63xx_nvram_init()`, `bcm63xx_nvram_get_name()`, `bcm63xx_nvram_get_mac_address()`, `bcm63xx_nvram_get_psi_size()`. Dependencies: `linux/bcm963xx_nvram.h`, checksum helper, CPU-specific cable-modem fallback. Integration: board detection and device registration consume board name, MAC pool, PSI size. Risks/study notes: checksum failure only warns; MAC allocation mutates a single global counter and assumes a contiguous address pool.

## `sources/bpf-next/arch/mips/bcm63xx/prom.c`
Purpose: very early BCM63xx PROM code: cache CBR, detect CPU, stop watchdog, gate off clocks, run board early init, and prepare SMP boot quirks. Important symbols: `prom_init()`, watchdog stop writes, `register_bmips_smp_ops()`, special CPU1 wake/revector path. Dependencies: CPU init, board PROM init, BMIPS SMP helpers, SoC clock-control masks. Integration: first-stage boot file before `plat_mem_setup()`. Risks/study notes: this aggressively disables hardware clocks early; SMP handling is intentionally partial/quirky and disables SMP for some chips.

## `sources/bpf-next/arch/mips/bcm63xx/reset.c`
Purpose: SoC-specific soft-reset bit mapping and exported core reset API. Important symbols: `bcm63xx_reset_bits` tables, `bcm63xx_core_set_reset()`, `bcm63xx_reset_bits_init()` choosing reset register per CPU. Dependencies: PERF soft-reset registers, CPU ID macros, spinlock. Integration: used by clock code and potentially drivers to pulse block resets. Risks/study notes: semantic is inverted at register level (`enable` clears bits in `__bcm63xx_core_set_reset`), so caller intent must match this API rather than raw register polarity.

## `sources/bpf-next/arch/mips/bcm63xx/setup.c`
Purpose: late BCM63xx platform setup for memory registration, reboot/halt, `/proc/cpuinfo` system string, timer frequency, and device registration. Important symbols: `bcm63xx_machine_reboot()`, `get_system_type()`, `plat_mem_setup()`, `bcm63xx_register_devices()`. Dependencies: memory size from CPU init, board setup, GPIO init, watchdog/PLL reset path. Integration: ties early PROM/CPU/board init into normal Linux arch callbacks. Risks/study notes: reboot path contains BCM6348 A1-specific reset-vector fallback; external IRQs are masked/cleared manually before reset.

## `sources/bpf-next/arch/mips/bcm63xx/timer.c`
Purpose: shared timer block API with callback registration, programming, and interrupt handling. Important symbols: `bcm63xx_timer_enable/disable/register/unregister/set/countdown`, `timer_interrupt()`, `periph_clk`. Dependencies: timer MMIO registers, raw spinlocks, generic clock API, requested timer IRQ. Integration: exposes arch timer hardware to other in-kernel consumers beyond CP0 timer. Risks/study notes: callbacks run under `timer_data_lock`; countdown conversion depends on `periph` clock being registered first.

## `sources/bpf-next/arch/mips/bmips/Kconfig`
Purpose: built-in DTB choice menu for generic BMIPS kernels when firmware does not provide a DTB. Important config: `DT_NONE` plus multiple Broadcom/board-specific `DT_*` options selecting `BUILTIN_DTB`. Integration: feeds DTB build and fallback logic in BMIPS boot. Study note: `DT_NONE` here does not mean “no DTBs built”; downstream Makefiles still build a bundle for selection/fallback.

## `sources/bpf-next/arch/mips/bmips/Makefile`
Purpose: build list for generic BMIPS support. Important role: compiles `setup.o`, `irq.o`, `dma.o`. Integration: this is the minimal BMIPS arch layer used by DT-driven generic kernels.

## `sources/bpf-next/arch/mips/bmips/dma.c`
Purpose: arch-wide DMA sync hook to flush BMIPS readahead cache after DMA. Important symbols: global `bmips_rac_flush_disable`, `arch_sync_dma_for_cpu_all()`. Dependencies: boot CPU type filter, BMIPS CBR base, raw MMIO to `BMIPS_RAC_CONFIG`. Integration: plugs into MIPS DMA map ops. Risks/study notes: only handles certain BMIPS cores; quirk logic elsewhere may disable flushes to avoid crashes.

## `sources/bpf-next/arch/mips/bmips/irq.c`
Purpose: generic BMIPS DT-based IRQ setup. Important symbols: `smp_intc_dt_match`, `get_c0_compare_int()`, `arch_init_irq()`, `IRQCHIP_DECLARE` for MIPS CPU interrupt controller. Dependencies: OF/irqchip framework, BMIPS SMP IRQ affinity flag `bmips_tp1_irqs`. Integration: used by DT-based BMIPS generic boots instead of legacy board-specific IRQ code. Study note: SMP IRQ affinity support is conditionally disabled if the DT interrupt controller is not one of the known compatible blocks.

## `sources/bpf-next/arch/mips/bmips/setup.c`
Purpose: DT-driven generic BMIPS boot/setup with firmware CFE init, SoC quirks, DT selection, timer frequency, and optional CBR override from DT. Important symbols: `bmips_quirk_list`, `prom_init()`, `plat_mem_setup()`, `device_tree_init()`, `bcm63xx_fixup_cpu1()`, `bmips_init_cfe()`. Dependencies: BMIPS CPU/SMP helpers, CFE API, OF flat tree, memblock, DT properties such as `mips-hpt-frequency` and `brcm,bmips-cbr-reg`. Integration: central generic BMIPS bring-up path. Risks/study notes: several quirks forcibly disable SMP or relocate exception vectors; DT-provided CBR is sanity-checked against DRAM to avoid aliasing disasters.

## `sources/bpf-next/arch/mips/boot/Makefile`
Purpose: top-level MIPS boot image build rules for raw binaries, ECOFF, srec, compressed variants, uImages, and FIT/ITB images. Important configuration: compression suffix selection via `CONFIG_KERNEL_*`, U-Boot load/entry addresses from `VMLINUX_*`, ITS preprocessing with `ADDR_BITS`/`itb_addr_cells`. Integration: turns `vmlinux` into multiple firmware-consumable artifacts. Risks/study notes: build outputs vary materially by compression and platform ITS inputs; section stripping removes MIPS metadata sections from exported images.

## `sources/bpf-next/arch/mips/boot/compressed/Makefile`
Purpose: build the self-decompressing `vmlinuz`/`uzImage` path and its support objects/tools. Important configuration: fixed `BOOT_HEAP_SIZE`, filtered compiler flags, selected decompressor tool per `CONFIG_KERNEL_*`, computed `VMLINUZ_LOAD_ADDRESS` via host tool unless overridden. Integration: packages compressed kernel payload into `piggy.o` and links boot stub `head.o` + decompressor code. Risks/study notes: load-address calculation must avoid overlap with the compressed payload; debug UART choice is platform-config sensitive.

## `sources/bpf-next/arch/mips/boot/compressed/ashldi3.c`
Purpose: thin wrapper including shared 64-bit shift helper into compressed boot build. Integration: pulled when certain decompressors/toolchains need software helper support. Study note: no local logic; ABI relevance is that zboot cannot rely on full libgcc.

## `sources/bpf-next/arch/mips/boot/compressed/bswapdi.c`
Purpose: thin wrapper including shared 64-bit byte-swap helper for compressed boot. Integration: used especially for ZSTD path per Makefile. Study note: no platform logic here.

## `sources/bpf-next/arch/mips/boot/compressed/bswapsi.c`
Purpose: thin wrapper including shared 32-bit byte-swap helper for compressed boot. Integration: always part of base zboot objects. Study note: minimal build glue only.

## `sources/bpf-next/arch/mips/boot/compressed/calc_vmlinuz_load_addr.c`
Purpose: host tool that computes a safe load address for the compressed kernel image after the uncompressed `vmlinux.bin`. Important symbols: `main()`, `stat()`, parsing hex load address, 64 KiB alignment logic. Integration: used by compressed boot Makefile when `CONFIG_ZBOOT_LOAD_ADDRESS` is not fixed. Risks/study notes: alignment formula always adds padding even when already aligned, so the result is strictly above the end of `vmlinux.bin`.

## `sources/bpf-next/arch/mips/boot/compressed/clz_ctz.c`
Purpose: thin wrapper including shared count-leading/trailing-zero helpers for compressed boot. Integration: added for ZSTD support. Study note: no local behavior.

## `sources/bpf-next/arch/mips/boot/compressed/dbg.c`
Purpose: generic debug-output helpers for pre-boot decompressor. Important symbols: weak `putc()`, `puts()`, `puthex()`. Dependencies: actual `putc` provider from platform-specific UART glue. Integration: used when `CONFIG_DEBUG_ZBOOT` is enabled. Risks/study notes: `puthex()` prints only 8 hex nybbles despite taking `unsigned long long`, so upper bits are dropped on 64-bit values.

## `sources/bpf-next/arch/mips/boot/compressed/decompress.c`
Purpose: core self-decompressor logic for MIPS zboot. Important symbols: `free_mem_ptr/free_mem_end_ptr`, `error()`, algorithm-specific `__decompress` inclusions, stack protector guard/fail handler, `decompress_kernel()`. Dependencies: selected decompressor backends from `lib/`, linker symbols `__image_begin/__image_end`, optional raw appended DTB support. Integration: called from `head.S` before jumping into the real kernel entry. Risks/study notes: no cache flush after decompression (`FIXME`); appended DTB placement depends on embedded image size trailer and alignment assumptions.

## `sources/bpf-next/arch/mips/boot/compressed/decompress.h`
Purpose: shared interface for compressed boot objects. Important symbols: image linker symbol declarations, debug-output APIs or no-op macros, `__appended_dtb`, `decompress_kernel()`. Integration: included by decompressor, debug, and UART glue files. Study note: debug functions compile away completely when `CONFIG_DEBUG_ZBOOT` is off.

## `sources/bpf-next/arch/mips/boot/compressed/dummy.c`
Purpose: placeholder object used to create `piggy.o` via objcopy section injection. Integration: supplies a trivial ELF container for embedding `.image`. Study note: no runtime role.

## `sources/bpf-next/arch/mips/boot/compressed/head.S`
Purpose: compressed-kernel entry stub. Important flow: save firmware args `a0-a3`, clear BSS, set heap/stack, call `decompress_kernel`, then restore args and jump to `KERNEL_ENTRY`. Dependencies: linker symbols, boot heap/stack commons, decompressor C entry point. Integration: first executed code in `vmlinuz`. Risks/study notes: stack is a fixed 8 KiB buffer; after decompression it unconditionally jumps to configured kernel entry address.

## `sources/bpf-next/arch/mips/boot/compressed/string.c`
Purpose: tiny freestanding `memcpy`/`memset`/weak `memmove` implementations for zboot. Dependencies: none beyond basic types. Integration: avoids pulling in full libc/kernel string code in the decompressor environment. Study note: intentionally simple byte loops, prioritizing independence over performance.

## `sources/bpf-next/arch/mips/boot/compressed/uart-16550.c`
Purpose: generic 16550-based `putc()` backend for zboot debugging on several MIPS platforms. Important symbols: board-selected `PORT(offset)` definitions, `serial_in/out()`, `putc()`. Dependencies: compile-time machine macros and UART register layout. Integration: included only when `CONFIG_SYS_SUPPORTS_ZBOOT_UART16550` and platform selection match. Risks/study notes: build breaks intentionally if no `PORT` is defined; TX wait has a bounded timeout but still writes the byte afterward.

## `sources/bpf-next/arch/mips/boot/compressed/uart-alchemy.c`
Purpose: Alchemy-specific zboot `putc()` backend. Important symbol: `alchemy_uart_putchar()` wrapper. Integration: selected for `CONFIG_MIPS_ALCHEMY`. Study note: very thin hardware glue.

## `sources/bpf-next/arch/mips/boot/compressed/uart-ath79.c`
Purpose: ath79-specific zboot UART backend by directly including ath79 early printk implementation. Integration: selected for `CONFIG_ATH79` debug zboot builds. Risks/study notes: inclusion-by-source means zboot inherits ath79 early printk’s polling and SoC-detection behavior exactly.

## `sources/bpf-next/arch/mips/boot/compressed/uart-prom.c`
Purpose: zboot `putc()` backend that delegates to firmware/arch `prom_putchar()`. Integration: used when platform early PROM output is already available. Study note: keeps decompressor serial support decoupled from UART hardware details.

## `sources/bpf-next/arch/mips/boot/dts/Makefile`
Purpose: top-level DTB subdirectory enumeration for MIPS boot assets. Integration: causes all listed vendor DT directories to participate in DTB builds. Study note: purely build routing, no per-board logic.

## `sources/bpf-next/arch/mips/boot/dts/brcm/Makefile`
Purpose: Broadcom/BMIPS DTB build list. Important config: maps BMIPS built-in DT options to concrete `.dtb` files; `CONFIG_DT_NONE` still builds a broad DTB set. Integration: supports generic BMIPS fallback DT selection and standalone DTB outputs. Study note: names align with BMIPS Kconfig choices and some BCM63xx boards.

## `sources/bpf-next/arch/mips/boot/dts/cavium-octeon/Makefile`
Purpose: list Octeon DTBs for `CONFIG_CAVIUM_OCTEON_SOC`. Integration: adds two SoC-family DTBs to the MIPS build. Study note: simple config-to-artifact mapping only.

## `sources/bpf-next/arch/mips/boot/dts/econet/Makefile`
Purpose: build the Econet SmartFiber DTB when selected. Integration: single-DTB directory entry. Study note: trivial make fragment.

## `sources/bpf-next/arch/mips/boot/dts/img/Makefile`
Purpose: build IMG Boston/Marduk FIT-image DTBs under their configs. Integration: separate config symbols drive two DTB targets. Study note: indicates FIT-image-oriented DT usage for these platforms.

## `sources/bpf-next/arch/mips/boot/dts/ingenic/Makefile`
Purpose: build list for Ingenic board DTBs. Integration: config symbols map directly to specific board `.dtb` files. Study note: no conditional logic beyond symbol presence.

## `sources/bpf-next/arch/mips/boot/dts/lantiq/Makefile`
Purpose: build Danube Easy50712 DTB when selected. Integration: single-board DTB mapping. Study note: minimal.

## `sources/bpf-next/arch/mips/boot/dts/loongson/Makefile`
Purpose: build Loongson DTBs, with override support via `CONFIG_BUILTIN_DTB_NAME`. Important configuration: if a builtin DTB name is set, only that DTB is built; otherwise default families are emitted. Integration: supports both generic multi-DTB and single-builtin workflows. Risks/study notes: `CONFIG_BUILTIN_DTB_NAME` bypasses the normal per-machine lists.

## `sources/bpf-next/arch/mips/boot/dts/mobileye/Makefile`
Purpose: build Mobileye EPM DTBs for EyeQ5/EyeQ6 variants. Integration: config-driven DTB selection. Study note: straight artifact list.

## `sources/bpf-next/arch/mips/boot/dts/mscc/Makefile`
Purpose: build MSCC/VCoreIII family DTBs. Integration: multiple board DTBs under `CONFIG_SOC_VCOREIII`. Study note: one config enables a whole family bundle.

## `sources/bpf-next/arch/mips/boot/dts/mti/Makefile`
Purpose: build Malta and SEAD3 DTBs under their configs. Integration: MIPS reference/development board DT assets. Study note: simple list.

## `sources/bpf-next/arch/mips/boot/dts/ni/Makefile`
Purpose: build the NI169445 FIT-image DTB. Integration: single-DTB config mapping. Study note: minimal.

## `sources/bpf-next/arch/mips/boot/dts/pic32/Makefile`
Purpose: build PIC32 DTBs, with `CONFIG_DTB_PIC32_NONE` still producing the default DTB. Integration: similar fallback pattern to BMIPS `DT_NONE`. Study note: “NONE” here means no single forced builtin choice, not no output.

## `sources/bpf-next/arch/mips/boot/dts/qca/Makefile`
Purpose: build ath79/QCA DTBs when `CONFIG_ATH79` is enabled. Integration: board DT set for QCA MIPS platforms. Study note: artifact list aligns with ath79 machine family in earlier files.

## `sources/bpf-next/arch/mips/boot/dts/ralink/Makefile`
Purpose: build Ralink/MediaTek MIPS DTBs across several SoCs/boards. Integration: some configs select one DTB, `CONFIG_SOC_MT7621` selects a bundle. Study note: mixed single-board and family-bundle style.

## `sources/bpf-next/arch/mips/boot/dts/realtek/Makefile`
Purpose: build Realtek RTL MIPS DTBs. Integration: one config produces both listed DTBs. Study note: simple DT artifact list.

## `sources/bpf-next/arch/mips/boot/dts/xilfpga/Makefile`
Purpose: build the Xilinx FPGA `nexys4ddr.dtb` for FIT-image config. Integration: single-target DTB rule. Study note: trivial make fragment.

## `sources/bpf-next/arch/mips/boot/ecoff.h`
Purpose: host-side ECOFF format definitions used by MIPS boot image tooling. Important symbols: `FILHDR`, `SCNHDR`, `AOUTHDR`, magic values, `N_TXTOFF`/`N_DATOFF` macros. Integration: consumed by `elf2ecoff` build tool from the boot Makefile. Risks/study notes: structure layout and offset macros are ABI-sensitive; endianness magic values matter for correctly generating legacy bootable images.
