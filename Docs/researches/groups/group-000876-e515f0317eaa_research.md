## `sources/bpf-next/arch/sh/boards/mach-dreamcast/rtc.c`
Purpose: Dreamcast RTC glue that exposes the AICA RTC as a `rtc-generic` platform device. Important symbols: `TWENTY_YEARS` encodes the 1950-to-1970 epoch shift, `AICA_RTC_SECS_H/L` are the 16-bit-backed MMIO halves, and `aica_rtc_gettimeofday()` / `aica_rtc_settimeofday()` use double-read / readback loops to stabilize a 32-bit seconds counter before converting with `rtc_time64_to_tm()` / `rtc_tm_to_time64()`. Dependencies/integration: raw MMIO helpers, RTC core, platform-device registration via `arch_initcall(aica_time_init)`. Risks/study: hard-coded epoch math and unchecked wrap assumptions are board-specific; no explicit lock exists, so correctness relies on the hardware’s simple counter semantics and retry loops.

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/setup.c`
Purpose: minimal machine-vector definition for Sega Dreamcast. Important symbols: `dreamcast_setup()` sets `__set_io_port_base(P2SEG)` for the GAPS PCI bridge, and `mv_dreamcast` wires `systemasic_irq_demux` / `systemasic_irq_init` into the SH machine vector. Dependencies/integration: depends on SH machvec/IRQ infrastructure and System ASIC helpers from `mach/sysasic.h`. Risks/study: almost all platform behavior is delegated elsewhere; this file mainly establishes address-space and IRQ entry points.

## `sources/bpf-next/arch/sh/boards/mach-ecovec24/Makefile`
Purpose: build selection for EcoVec board objects. Important configuration: always links `setup.o` and `sdram.o`. Integration role: ensures board init code and suspend/self-refresh assembly are present in the final image. Risks/study: suspend support is mandatory here because `sdram.o` is unconditional.

## `sources/bpf-next/arch/sh/boards/mach-ecovec24/sdram.S`
Purpose: self-contained suspend/resume SDRAM controller sequences for EcoVec24, intended to be copied to on-chip memory and executed from there. Important symbols: `ecovec24_sdram_enter_*` and `ecovec24_sdram_leave_*`; the leave path branches on `SH_SLEEP_MODE` and `SUSP_SH_RSTANDBY`, with a full DBSC reinitialization path including timing, mode-register, and dummy-read steps. Dependencies/integration: uses `romimage-macros.h` helpers like `ED` / `WAIT`, and is registered from board setup through `sh_mobile_register_self_refresh()`. Risks/study: register values are fully magic-numbered and timing-sensitive; any DRAM part or power-mode mismatch would break resume very early.

## `sources/bpf-next/arch/sh/boards/mach-ecovec24/setup.c`
Purpose: full board bring-up for the SH7724 EcoVec platform, including device descriptions, pinmuxing, clocks, regulators, I2C/SPI population, USB mode selection, CEU DMA reservation, and suspend hooks. Important symbols/configuration: large sets of `platform_device`, `resource`, and `*_plat_data` structures for flash, Ethernet, USB host/device/USBHS, LCDC/backlight, CEU, I2C sensors/codecs, KEYSC, touchscreen, SDHI/MMCIF/MMC-over-SPI, FSI audio, IrDA, and VOU; `arch_setup()` performs raw GPIO and MMIO sequencing, while `devices_setup()` loads the MAC from EEPROM and `ecovec_mv_mem_reserve()` reserves coherent CEU memory via `memblock_*`. Dependencies/integration: tightly coupled to SH7724 pin functions, SH clock framework, DMA coherent-memory declarations, regulator/gpiod lookup tables, and initcall ordering (`arch_initcall`, `device_initcall`). Risks/study: this file is the board’s integration hub and is full of mode-switch assumptions (`CONFIG_*`, DIP-switch positions, GPIO polarity, hard-coded clocks, direct register writes); failures in init ordering or missing GPIO/clock requests can silently disable subsystems.

## `sources/bpf-next/arch/sh/boards/mach-highlander/Kconfig`
Purpose: Kconfig choice for Highlander board variants. Important configuration: mutually exclusive `SH_R7780RP`, `SH_R7780MP`, and `SH_R7785RP`, each gated by CPU subtype; `SH_R7785RP` also selects `GPIOLIB`. Integration role: drives which IRQ/pinmux objects get linked and which machine behavior `setup.c` expects. Risks/study: several source files are variant-specific, so incorrect board selection changes both device inventory and interrupt routing.

## `sources/bpf-next/arch/sh/boards/mach-highlander/Makefile`
Purpose: build routing for Highlander board support. Important configuration: always links `setup.o`, then selects one IRQ implementation per board and conditionally builds `pinmux-r7785rp.o`; `psw.o` is excluded for `CONFIG_SH_R7785RP=y`. Integration role: maps Kconfig board choice directly to hardware-specific interrupt and push-switch support. Risks/study: `psw.o` behavior depends both on board variant and `CONFIG_PUSH_SWITCH`.

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780mp.c`
Purpose: FPGA interrupt-controller description for the R7780MP board. Important symbols: `vectors[]`, `mask_registers[]`, `irl2irq[]`, and `highlander_plat_irq_setup()`; it probes board identity by reading `0xa4000700`, registers an INTC descriptor, and returns an IRL-to-IRQ translation table. Dependencies/integration: consumed by `mach-highlander/setup.c` for chained IRQ demux setup. Risks/study: hardware detection is a raw magic-value comparison, and the mask layout encodes board wiring implicitly.

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780rp.c`
Purpose: interrupt-controller setup for the R7780RP-1 board. Important symbols: same pattern as the MP file, but includes `PCI_A`..`PCI_D` and deliberately maps them to CPU vectors `65`..`68` with a “dirty” overwrite comment; detection is `__raw_readw(0xa5000600)`. Dependencies/integration: exports `highlander_plat_irq_setup()` for common board setup. Risks/study: reusing CPU vector numbers for board PCI interrupts is explicitly hacky and worth checking if IRQ interactions change.

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7785rp.c`
Purpose: interrupt-controller description for R7785RP, including extra external-bus IRQ lines and FPGA priority programming. Important symbols: two mask registers (`IRLMCR1/2`), `irl2irq[]`, and `highlander_plat_irq_setup()` which additionally clears `PA_IRLSSR1` and programs `PA_IRLPRA`..`PA_IRLPRF`. Dependencies/integration: used by common Highlander IRQ init. Risks/study: unlike other variants this file actively programs FPGA interrupt priorities, so it is both detection and policy.

## `sources/bpf-next/arch/sh/boards/mach-highlander/pinmux-r7785rp.c`
Purpose: minimal pinmux setup for R7785RP SCIF0 pins. Important symbols: `highlander_plat_pinmux_setup()` requests `GPIO_FN_SCIF0_*`. Dependencies/integration: invoked unconditionally from common `highlander_setup()`, but only built for `CONFIG_SH_R7785RP`. Risks/study: very small, but the common callsite means the build system must ensure a matching implementation is present.

## `sources/bpf-next/arch/sh/boards/mach-highlander/psw.c`
Purpose: push-switch platform-device wrapper and shared IRQ handler for Highlander debug-board switches `s2`/`s3`/`s4`. Important symbols: `psw_irq_handler()` reads `PA_DBSW`, latches per-switch state via `push_switch_platform_info.bit`, schedules debounce timers, and clears IRQ status bits by writing `(0x7 << 12)` back. Dependencies/integration: depends on the generic `push-switch` driver to own debounce/state, and registers three devices from `module_init(psw_init)`. Risks/study: all three devices share one IRQ resource and one board status register; correct behavior relies on the generic driver’s shared-IRQ and timer logic.

## `sources/bpf-next/arch/sh/boards/mach-highlander/setup.c`
Purpose: common Highlander machine-vector and device bring-up for multiple board variants. Important symbols/configuration: platform devices for USB host/peripheral, CF IDE, heartbeat, AX88796, NOR flash, SMBus, and optional trapped-I/O CF mediation; `highlander_setup()` prints board/FPGA version, enables clocks, powers SD on R7780RP, and sets `pm_power_off`; `highlander_init_irq()` pulls an `irl2irq` map from the variant IRQ file and installs IRL demux. Dependencies/integration: spans SH clock framework, `clkdev`, trapped I/O, I2C board info, board-detection helpers (`mach_is_*`), and machine-vector hooks. Risks/study: board-specific behavior is spread across compile-time config and runtime board ID checks; the CF “trapped I/O” workaround is important because drivers expect 8-bit ATA ops on a 16-bit-only bus.

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/Makefile`
Purpose: build rules for HP6xx support. Important configuration: always links `setup.o`; adds `pm.o` and `pm_wakeup.o` under `CONFIG_PM`, and `hp6xx_apm.o` under `CONFIG_APM_EMULATION`. Integration role: cleanly separates basic board init from optional power-management stacks. Risks/study: suspend support is split between C and assembly objects and only exists when PM is enabled.

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/hp6xx_apm.c`
Purpose: BIOS-less APM emulation for HP6x0 handhelds. Important symbols: ADC-derived battery heuristics in `hp6x0_apm_get_power_status()`, button IRQ handler `hp6x0_apm_interrupt()` queuing `APM_USER_SUSPEND`, and `hp6x0_apm_init()` installing `apm_get_power_status`. Dependencies/integration: uses `adc_single()`, board GPIO status (`PGDR_MAIN_BATTERY_OUT`), and APM emulation globals from `linux/apm-emulation.h`. Risks/study: charge and battery-life estimates are deliberately rough constants; there is no filtering/clamping, so bad ADC values could yield nonsensical percentages.

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/pm.c`
Purpose: suspend-to-RAM path for HP6x0, including low-level watchdog, PLL, self-refresh, and HD64461 state handling. Important symbols: `pm_enter()` performs VBR relocation to a temporary wakeup handler page, enters self-refresh and `cpu_sleep()`, then restores clocks and standby state; `hp6x0_pm_enter()` wraps board-specific peripheral quiesce/restore and registers `hp6x0_pm_ops` at `late_initcall`. Dependencies/integration: SH watchdog, frequency control, DAC, HD64461 companion chip, wakeup stub symbols from `pm_wakeup.S`, and generic suspend core. Risks/study: this is fragile resume machinery with handwritten clock ordering and temporary exception-vector replacement; failures here are likely catastrophic and hard to debug.

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/pm_wakeup.S`
Purpose: tiny wakeup stub copied into the temporary VBR area used by `pm.c`. Important symbols: `wakeup_start` clears the standby bit, re-enables refresh via hard-coded `MCR` value `0x0524`, then jumps to `handle_interrupt`; `wakeup_end` bounds the blob size. Dependencies/integration: `pm.c` copies this blob into a freshly allocated page at `INTR_OFFSET`. Risks/study: depends on exact register semantics and on `handle_interrupt` being a valid resume target in the restored kernel context.

## `sources/bpf-next/arch/sh/boards/mach-hp6xx/setup.c`
Purpose: base HP6xx board setup and device registration. Important symbols: platform devices for CF IDE, `jornada680_kbd`, and `dac_audio`; `dac_audio_start/stop()` manipulate both HD64461 and PKDR speaker bits around SH DAC enable/disable; `hp6xx_setup()` configures companion-chip standby and touchscreen scan pins. Dependencies/integration: machine vector provides `mv_setup` and `mv_init_irq`, while devices are registered via `device_initcall`. Risks/study: many writes assume exact HD64461 / port register defaults, and audio control toggles two speaker paths for different submodels.

## `sources/bpf-next/arch/sh/boards/mach-kfr2r09/Makefile`
Purpose: build rules for KFR2R09. Important configuration: always links `setup.o` and `sdram.o`; adds `lcd_wqvga.o` only if `CONFIG_FB_SH_MOBILE_LCDC` is enabled. Integration role: ties panel helper code directly to LCDC support. Risks/study: `setup.c` references panel callbacks, so the config linkage between LCDC and `lcd_wqvga.o` matters.

## `sources/bpf-next/arch/sh/boards/mach-kfr2r09/lcd_wqvga.c`
Purpose: LCD module bring-up for the on-board Hitachi TX07D34VM0AAA driven by an R61517-compatible controller over the LCDC SYS18 bus. Important symbols: register/data helper routines, `read_device_code()` expecting `0x01221517`, `display_on()` with long initialization sequences, `kfr2r09_lcd_setup()` doing GPIO reset/protect sequencing, and `kfr2r09_lcd_start()` issuing `0x2c` memory-write start. Dependencies/integration: consumed by the board LCDC config in `setup.c` through `panel_cfg.setup_sys` / `start_transfer`. Risks/study: the panel programming is almost entirely magic register streams; device-code mismatch aborts probe, and the clear loop is large and synchronous.

## `sources/bpf-next/arch/sh/boards/mach-kfr2r09/sdram.S`
Purpose: board-specific SDRAM self-refresh and resume sequences for KFR2R09. Important symbols: `kfr2r09_sdram_enter_*` and `leave_*`; non-reset-standby resume does a short DBSC re-enable, while reset-standby executes a compact full reinit with hard-coded timing and refresh values. Dependencies/integration: exported to `setup.c` via `sh_mobile_register_self_refresh()`. Risks/study: all controller programming is board/DRAM-specific magic; unlike EcoVec, the reset-standby path is shorter and omits mode-register choreography seen elsewhere.

## `sources/bpf-next/arch/sh/boards/mach-kfr2r09/setup.c`
Purpose: complete board integration for KFR2R09, covering flash, keypad, LCDC, USB gadget mode, CEU camera, SDHI, suspend, regulators, boot-mode pins, and reserved camera DMA memory. Important symbols/configuration: extensive `platform_device`/`resource` tables, panel callbacks tied to `kfr2r09_lcd_*`, I2C helper functions that twiddle an external chip at `0x09`, `kfr2r09_usb0_gadget_setup()` that conditionally exposes USB gadget only when cable-detect and I2C setup succeed, and `kfr2r09_mv_mem_reserve()` for CEU coherent memory. Dependencies/integration: SH7724 GPIO/pinmux, clock aliases (`video_clk` for camera), regulator framework, gpiod lookup tables, memblock, and initcalls. Risks/study: several device enables depend on side-effectful I2C writes to an external controller; `clk_enable(clk_get(...))` is used without retaining the clock handle, and many raw register writes assume the board’s external bus and mux defaults.

## `sources/bpf-next/arch/sh/boards/mach-landisk/Makefile`
Purpose: build list for LANDISK support. Important configuration: always links `setup.o`, `irq.o`, `psw.o`, and `gio.o`. Integration role: LANDISK support includes both core board init and two auxiliary drivers (push-switch and raw GIO char device). Risks/study: unlike many board directories, this one embeds board-specific user-facing drivers, not just init code.

## `sources/bpf-next/arch/sh/boards/mach-landisk/gio.c`
Purpose: board-specific character driver exposing arbitrary GIO MMIO reads/writes through ioctls. Important symbols: single-open enforcement via `openCnt`, stateful address selection with `GIODRV_IOCSGIOSETADDR`, width-specific access cases in `gio_ioctl()`, and a `cdev` allocated in `gio_init()`. Dependencies/integration: user API is defined in `mach-landisk/mach/gio.h`; device lifetime is module-based, separate from platform devices. Risks/study: this is effectively privileged raw MMIO access from userspace, with only minimal alignment checks and a global shared target address.

## `sources/bpf-next/arch/sh/boards/mach-landisk/irq.c`
Purpose: LANDISK FPGA interrupt-controller description. Important symbols: interrupt source enum, `vectors_landisk[]`, `mask_registers_landisk[]`, and `init_landisk_IRQ()` which registers the controller and clears power-interrupt status. Dependencies/integration: machine vector in `setup.c` uses `init_landisk_IRQ`. Risks/study: interrupt mapping is compact but fully board-wired; clearing `PA_PWRINT_CLR` during init is necessary to avoid stale switch/power IRQs.

## `sources/bpf-next/arch/sh/boards/mach-landisk/psw.c`
Purpose: push-switch device registration for power and three USL-5P buttons. Important symbols: `psw_irq_handler()` reads inverted `PA_STATUS`, schedules debounce when a configured bit is asserted, and clears IRQ status via `PA_PWRINT_CLR`; four `push-switch` platform devices share either `IRQ_POWER` or `IRQ_BUTTON`. Dependencies/integration: relies on the generic push-switch driver for user-visible behavior. Risks/study: all button interpretation depends on shared board status bits and shared IRQ lines; only press detection is visible here.

## `sources/bpf-next/arch/sh/boards/mach-landisk/setup.c`
Purpose: main LANDISK machine setup and CF/RTC platform registration. Important symbols: `landisk_power_off()` writes `PA_SHUTDOWN`, `landisk_devices_setup()` remaps Area5 I/O with `ioremap_prot()` to populate CF IDE resources, and `landisk_setup()` enables identity-mapped I/O, turns on LEDs, and installs `pm_power_off`. Dependencies/integration: machine vector hooks into `init_landisk_IRQ`; CF device uses `pata_platform`. Risks/study: CF resource addresses are computed from a runtime remap, so failures in the PCC-style mapping block storage bring-up entirely.

## `sources/bpf-next/arch/sh/boards/mach-lboxre2/Makefile`
Purpose: build rules for L-BOX RE2. Important configuration: always links `setup.o` and `irq.o`. Integration role: minimal board-support slice. Risks/study: no optional subdevices or config fanout here.

## `sources/bpf-next/arch/sh/boards/mach-lboxre2/irq.c`
Purpose: simple IRQ setup for L-BOX RE2 using IMASK-style board IRQ lines. Important symbols: `init_lboxre2_IRQ()` calls `make_imask_irq()` on CF, PCI, and Ethernet IRQ constants. Dependencies/integration: machine vector in `setup.c` points here. Risks/study: no demux or masking policy beyond converting fixed lines into IMASK IRQs.

## `sources/bpf-next/arch/sh/boards/mach-lboxre2/setup.c`
Purpose: CF IDE platform setup for L-BOX RE2 and machine-vector registration. Important symbols: static CF resource templates in I/O space, `lboxre2_devices_setup()` which remaps Area5 I/O and offsets the resources, and `mv_lboxre2` which only installs `mv_init_irq`. Dependencies/integration: uses `pata_platform` and PCC-style `ioremap_prot()`. Risks/study: like LANDISK/SH03, storage depends on a successful runtime I/O-window mapping.

## `sources/bpf-next/arch/sh/boards/mach-migor/Kconfig`
Purpose: Kconfig choice for Migo-R LCD panel type. Important configuration: mutually exclusive `SH_MIGOR_QVGA` and `SH_MIGOR_RTA_WVGA`, defaulting to QVGA. Integration role: controls which LCDC interface mode and optional panel helper object are compiled. Risks/study: `setup.c` has large `#if` blocks tied directly to this choice.

## `sources/bpf-next/arch/sh/boards/mach-migor/Makefile`
Purpose: build rules for Migo-R. Important configuration: always links `setup.o` and `sdram.o`, and conditionally links `lcd_qvga.o` only for `CONFIG_SH_MIGOR_QVGA`. Integration role: keeps QVGA panel code out of WVGA builds. Risks/study: the LCD helper object is configuration-coupled to panel type, not just to LCDC presence.

## `sources/bpf-next/arch/sh/boards/mach-migor/lcd_qvga.c`
Purpose: panel-specific initialization for the Migo-R QVGA module over a SYS-80 16-bit interface. Important symbols: `adjust_reg18()` remaps 16-bit register/data words onto the LCDC’s 18-bit wiring, `read_reg16()` expects device code `0x1505`, and `migor_lcd_qvga_setup()` executes several hard-coded “magic” register sequences before clearing GRAM. Dependencies/integration: hooked from `setup.c` via `panel_cfg.setup_sys`. Risks/study: data-lane bit-shuffling is hardware-specific and easy to break; the clear loop assumes 256 words per line, which is explicitly called out.

## `sources/bpf-next/arch/sh/boards/mach-migor/sdram.S`
Purpose: self-refresh enter/leave code for Migo-R using the SBSC, not DBSC. Important symbols: `migor_sdram_enter_*` disables power-down and enables self-refresh by editing `SDCR0`; `leave_*` restores auto-refresh and updates `RTCNT` from `RTCOR`. Dependencies/integration: registered from `setup.c` for suspend modes `SUSP_SH_STANDBY | SUSP_SH_SF`. Risks/study: very small but register-bit manipulations are opaque; this path is simpler than later SH7724 boards.

## `sources/bpf-next/arch/sh/boards/mach-migor/setup.c`
Purpose: full Migo-R board bring-up across Ethernet, keypad, NOR/NAND, LCDC, CEU, SDHI, I2C devices, audio clocking, suspend, and CEU memory reservation. Important symbols/configuration: `migor_nand_flash_cmd_ctl()` and `migor_nand_flash_ready()` implement board NAND wiring, LCDC config switches between WVGA RGB and QVGA SYS16A modes, `migor_devices_setup()` registers self-refresh code, configures BSC/NAND/SDHI/LCDC/CEU pins, slows `video_clk` to 10 MHz for signal quality, and separately initializes CEU coherent memory. Dependencies/integration: SH7722 clock/pinmux, regulator framework, gpiod lookups for camera/video decoder, I2C device registration, and memblock reservation. Risks/study: this file mixes electrical workarounds, media topology, and bus timing; panel choice changes both pinmux and LCDC bus protocol.

## `sources/bpf-next/arch/sh/boards/mach-r2d/Kconfig`
Purpose: board-revision selection for RTS7751R2D. Important configuration: `RTS7751R2D_PLUS` versus `RTS7751R2D_1`, with help text explaining slot count differences. Integration role: selects which IRQ maps and some device behavior are compiled. Risks/study: `irq.c` has separate controller tables for each revision, and `setup.c` conditionally exposes flash / IRQ use.

## `sources/bpf-next/arch/sh/boards/mach-r2d/Makefile`
Purpose: build rules for RTS7751R2D. Important configuration: always links `setup.o` and `irq.o`. Integration role: minimal split between machine init and interrupt setup. Risks/study: board revision differences are handled inside the C, not the make rules.

## `sources/bpf-next/arch/sh/boards/mach-r2d/irq.c`
Purpose: interrupt-controller setup for both R2D-1 and R2D-PLUS revisions, with runtime selection via FPGA version register. Important symbols: duplicated `vectors_*`, `mask_registers_*`, and `irl2irq_*` tables, shared `rts7751r2d_irq_demux()`, and `init_rts7751r2d_IRQ()` which inspects `PA_VERREG & 0xf0`. Dependencies/integration: machine vector uses both `mv_init_irq` and `mv_irq_demux`. Risks/study: board detection tolerates “manual says 0x00, reality 0x30” for R2D-1, which is useful hardware lore.

## `sources/bpf-next/arch/sh/boards/mach-r2d/setup.c`
Purpose: main platform inventory for RTS7751R2D, including CF IDE, SPI RTC, heartbeat, SM501, flash, trapped I/O, and power-off. Important symbols: `r2d_chip_select()` drives the Epson RTC CS line, `cf_trapped_io` converts unsupported 8-bit ATA accesses, `rts7751r2d_devices_setup()` conditionally registers flash only on R2D-PLUS, and `rts7751r2d_setup()` also tweaks SM501 DRAM control bits directly. Dependencies/integration: SPI bitbang-style SH SCI driver, SM501 framebuffer/USB/UART initdata, trapped I/O framework, and machine-vector power-off/IRQ hooks. Risks/study: direct SM501 DRAM programming is board-critical; the trapped-I/O ATA workaround is again essential for correctness.

## `sources/bpf-next/arch/sh/boards/mach-rsk/Kconfig`
Purpose: Kconfig choice for multiple RSK+ families. Important configuration: selectable `SH_RSK7201`, `SH_RSK7203`, `SH_RSK7264`, `SH_RSK7269`; later variants select `GPIOLIB`. Integration role: determines which device description file is linked in addition to common `setup.c`. Risks/study: common flash/regulator glue is shared, but Ethernet/LED/key wiring is variant-specific.

## `sources/bpf-next/arch/sh/boards/mach-rsk/Makefile`
Purpose: build routing for RSK boards. Important configuration: always links common `setup.o`, plus one variant-specific `devices-rsk*.o` depending on Kconfig. Integration role: clean separation between common flash/regulator support and per-board device inventories. Risks/study: `SH_RSK7201` has no dedicated device file in this manifest, so common setup appears to be all it gets here.

## `sources/bpf-next/arch/sh/boards/mach-rsk/devices-rsk7203.c`
Purpose: device inventory for RSK+7203: SMSC911x Ethernet, GPIO LEDs, and polled GPIO keys. Important symbols: `smsc911x_config`, LED/key tables, and `rsk7203_devices_setup()` which also requests SCIF0 pins, programs `CS1BCR`, and maps IRQ0 to Port B. Dependencies/integration: relies on generic `leds-gpio`, `gpio-keys-polled`, and `smsc911x` drivers. Risks/study: board Ethernet depends on both external bus timing (`CS1BCR`) and pinmux setup, not just platform-device registration.

## `sources/bpf-next/arch/sh/boards/mach-rsk/devices-rsk7264.c`
Purpose: minimal RSK+SH7264 device registration for SMSC911x Ethernet. Important symbols: `smsc911x_config`, fixed MMIO/IRQ resources, and `rsk7264_devices_setup()`. Dependencies/integration: only generic `smsc911x` platform support. Risks/study: no pinmux or bus-timing setup is visible here, so that must already be implicit or handled elsewhere.

## `sources/bpf-next/arch/sh/boards/mach-rsk/devices-rsk7269.c`
Purpose: minimal RSK+SH7269 Ethernet device registration. Important symbols: same pattern as SH7264 but IRQ polarity/type differ (`PUSH_PULL`), and `linux/gpio.h` is included though unused in the visible code. Dependencies/integration: generic `smsc911x` platform driver. Risks/study: the IRQ electrical mode is the key board-specific distinction here.

## `sources/bpf-next/arch/sh/boards/mach-rsk/setup.c`
Purpose: common RSK+ flash-partition and dummy-regulator setup. Important symbols: `dummy_supplies` feeding the SMSC911x supply names, flash partitions/platform data, and `rsk_devices_setup()` registering a fixed regulator and the flash device. Dependencies/integration: shared by all RSK variants through `device_initcall`. Risks/study: voltage is intentionally “dummy”; this is enough for consumer-supply resolution but not for real power control.

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/Kconfig`
Purpose: Kconfig wrapper for SDK7780 baseboard support. Important configuration: only `SH_SDK7780_BASE`, default yes when `SH_SDK7780`, gated by `CPU_SUBTYPE_SH7780`. Integration role: mostly documentation/config symmetry rather than variant fanout. Risks/study: no alternate board choices are defined in this snippet.

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/Makefile`
Purpose: build rules for SDK7780. Important configuration: always links `setup.o` and `irq.o`. Integration role: simple split between machine/device init and FPGA IRQ controller. Risks/study: no optional objects here.

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/irq.c`
Purpose: FPGA-backed interrupt controller setup for SDK7780. Important symbols: a single interrupt source enum (`SMC91C111`), `fpga_vectors`, `fpga_mask_registers`, and `init_sdk7780_IRQ()` which masks all FPGA interrupts, configures IRL pins through `FPGA_IMSR`, and registers the controller. Dependencies/integration: machine vector in `setup.c` points here. Risks/study: only Ethernet is represented in the visible interrupt table, so this file is intentionally narrow.

## `sources/bpf-next/arch/sh/boards/mach-sdk7780/setup.c`
Purpose: SDK7780 platform registration and early board print/pinmux work. Important symbols: heartbeat and SMC91x platform devices, `sdk7780_setup()` reading FPGA version/date registers and clearing `GPIO_PECR` for PCIC pinmux, and `sdk7780_devices_setup()` registering devices. Dependencies/integration: machine vector ties in setup and IRQ init. Risks/study: the printed version/date fields are purely informational; most board behavior is just static device publication.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/Makefile`
Purpose: build routing for SDK7786. Important configuration: always links `fpga.o`, `irq.o`, `nmi.o`, `setup.o`; optionally adds `gpio.o` for `CONFIG_GPIOLIB` and `sram.o` for `CONFIG_HAVE_SRAM_POOL`. Integration role: this board is split into reusable FPGA service layers. Risks/study: optional GPIO/SRAM support means some visible runtime features depend on generic kernel capabilities, not just board config.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/fpga.c`
Purpose: discover and initialize the SDK7786 FPGA mapping dynamically. Important symbols: `sdk7786_fpga_probe()` scans areas 0..6 for `SRSTR_MAGIC`, `sdk7786_fpga_base` stores the remapped base, and `sdk7786_fpga_init()` prints version/date using BCD conversion. Dependencies/integration: later files access the FPGA through `fpga_read_reg()` / `fpga_write_reg()` and assume this init ran first from `sdk7786_setup()`. Risks/study: a failed probe panics; board correctness depends on the FPGA section mapping registers being trustworthy.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/gpio.c`
Purpose: expose FPGA `USRGPIR` bits as Linux GPIO inputs. Important symbols: `usrgpir_gpio_chip` with only input/get operations, `usrgpir_gpio_setup()` registering the chip, and `usrgpir_gpio_get()` reading `USRGPIR`. Dependencies/integration: requires `sdk7786_fpga_init()` to have established register access, and only builds with `CONFIG_GPIOLIB`. Risks/study: this is read-only GPIO; there is no direction/output path because the underlying register is treated as inputs only.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/irq.c`
Purpose: initialize FPGA interrupt masking and route selected sources into CPU IRL pins. Important symbols: interrupt bit positions like `ETH_IRQ_BIT`, and `sdk7786_init_irq()` which enables priority encoding in `INTMSR`, clears status, unmasks Ethernet in `INTAMR`, and configures both IRL groups through `plat_irq_setup_pins()`. Dependencies/integration: uses the FPGA register accessor layer from `fpga.c`. Risks/study: this file does not create Linux IRQ mappings for each FPGA source; it configures upstream delivery only.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/nmi.c`
Purpose: early-parameter-controlled FPGA NMI source selection. Important symbols: `nmi_mode_setup()` parses `early_param("nmi_mode", ...)`, and `sdk7786_nmi_init()` programs `NMISR` and `NMIMR` based on manual/aux/any/masked modes. Dependencies/integration: called during board setup after FPGA init. Risks/study: invalid parameter strings degrade to `NMI_MODE_UNKNOWN` and effectively mask sources after a warning.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/setup.c`
Purpose: top-level SDK7786 machine setup, device publication, clock registration, I2C handoff, restart/power-off, and SMP registration. Important symbols/configuration: heartbeat/SMSC911x/dual-SMBus devices, `sdk7786_i2c_setup()` which hands I2C control to the FPGA and registers a `max6900`, `sdk7786_clk_init()` which fixes `extal` at 33.333 MHz and registers an FPGA PCIe clock, `sdk7786_restart()` and `sdk7786_power_off()` using FPGA control regs, and `sdk7786_setup()` which also installs `shx3_smp_ops`. Dependencies/integration: heavily dependent on `fpga.c`, `nmi.c`, clock/regulator frameworks, `machine_ops`, and machine vector hooks including `mv_clk_init` / `mv_mode_pins`. Risks/study: power-off waits in `cpu_sleep()` for an ACK bit that older/newer FPGA revisions treat differently; init ordering matters because most subsystems require FPGA discovery first.

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/sram.c`
Purpose: optional registration of a small FPGA SRAM window into the generic SRAM pool. Important symbols: `fpga_sram_init()` enables `LCLASR_FRAMEN`, derives the mapped area from `LCLASR_FPGA_SEL_*`, ioremaps a 2 KiB top-of-area window, and calls `gen_pool_add(sram_pool, ...)`. Dependencies/integration: builds only with `CONFIG_HAVE_SRAM_POOL`, and assumes FPGA access is already alive. Risks/study: the physical location is computed from FPGA mapping bits, so this is very board/FPGA-layout specific.

## `sources/bpf-next/arch/sh/boards/mach-se/7206/Makefile`
Purpose: build rules for SolutionEngine 7206. Important configuration: always links `setup.o` and `irq.o`. Integration role: minimal board-support pair. Risks/study: no optional peripherals in this make layer.

## `sources/bpf-next/arch/sh/boards/mach-se/7206/irq.c`
Purpose: custom IRQ chip for the SE7206 FPGA interrupt groups. Important symbols: hard-coded `INTSTS*`, `INTMSK*`, `INTSEL`, `IRQ*_IRQ` values, per-IRQ `enable/disable/eoi` functions that manipulate both CPU IPR and FPGA masks/status, and `make_se7206_irq()` that installs `handle_level_irq`. Dependencies/integration: machine vector uses `init_se7206_IRQ()`. Risks/study: three Linux IRQs each cover grouped FPGA sources, so mask/status bit layouts are central and non-obvious.

## `sources/bpf-next/arch/sh/boards/mach-se/7206/setup.c`
Purpose: device registration for SE7206 Ethernet and heartbeat, plus mode-pin declaration. Important symbols: `smc91x_device`, heartbeat bit positions, `se7206_devices_setup()`, and `se7206_mode_pins()` returning `MODE_PIN1 | MODE_PIN2`. Dependencies/integration: relies on `init_se7206_IRQ()` for IRQ 64 routing. Risks/study: very small file; hardware personality is mostly in `irq.c`.

## `sources/bpf-next/arch/sh/boards/mach-se/7343/Makefile`
Purpose: build rules for SolutionEngine 7343. Important configuration: always links `setup.o` and `irq.o`. Integration role: simple split. Risks/study: none beyond pairing with the IRQ-domain-based interrupt setup.

## `sources/bpf-next/arch/sh/boards/mach-se/7343/irq.c`
Purpose: CPLD-backed IRQ-domain implementation for SE7343. Important symbols: remapped `se7343_irq_regs`, linear `se7343_irq_domain`, chained demux `se7343_irq_demux()`, domain creation, generic-chip setup, and binding of FPGA sources behind CPU `IRQ0/1/4/5`. Dependencies/integration: `setup.c` later uses `irq_find_mapping()` against `se7343_irq_domain` to wire UART and USB IRQ resources dynamically. Risks/study: if domain creation fails, later device IRQ population also fails implicitly; this is a modernized design compared with older board files.

## `sources/bpf-next/arch/sh/boards/mach-se/7343/setup.c`
Purpose: SE7343 platform-device inventory for heartbeat, NOR flash, dual 8250 UARTs, and ISP116x USB host, with late binding of IRQ numbers from the FPGA IRQ domain. Important symbols: flash partitions, `serial_platform_data[]`, USB resource array with an IRQ filled in later, and `sh7343se_setup()` which programs FPGA/port mux registers. Dependencies/integration: depends on `se7343_irq_domain` exported from `irq.c`. Risks/study: dynamic IRQ mapping is the key integration point; device setup order assumes the IRQ domain is ready first.

## `sources/bpf-next/arch/sh/boards/mach-se/770x/Makefile`
Purpose: build rules for SolutionEngine 770x. Important configuration: always links `setup.o` and `irq.o`. Integration role: standard pair. Risks/study: board functionality is split between Super I/O setup and IPR registration.

## `sources/bpf-next/arch/sh/boards/mach-se/770x/irq.c`
Purpose: IPR-based interrupt-controller registration for multiple SH770x subtypes. Important symbols: `ipr_irq_table[]` differs for SH7705 vs others, `ipr_offsets[]` point at `BCR_ILCR*`, and `init_se_IRQ()` clears all IPRs before `register_ipr_controller()`. Dependencies/integration: machine vector from `setup.c` uses this init path. Risks/study: the IRQ table doubles as documentation for PC-like Super I/O wiring; compile-time CPU subtype changes the whole mapping.

## `sources/bpf-next/arch/sh/boards/mach-se/770x/setup.c`
Purpose: SolutionEngine 770x Super I/O configuration and device inventory. Important symbols: `smsc_setup()` enters SMSC config mode and programs FDC/COM1/COM2/RTC/AUXIO, CF IDE and heartbeat platform devices, optional SH771x Ethernet devices, and `se_devices_setup()` calling `mrshpc_setup_windows()`. Dependencies/integration: depends on the SMSC37C93x programming interface and MR-SHPC window setup. Risks/study: this file mixes legacy PC-style Super I/O setup with SH board resources; misprogramming the SMSC config path can break multiple peripherals at once.

## `sources/bpf-next/arch/sh/boards/mach-se/7721/Makefile`
Purpose: build rules for SolutionEngine 7721. Important configuration: always links `setup.o` and `irq.o`. Integration role: standard pair. Risks/study: none notable.

## `sources/bpf-next/arch/sh/boards/mach-se/7721/irq.c`
Purpose: very small INTC registration for the SE7721 MRSHPC interrupt line. Important symbols: one source enum (`MRSHPC`), a priority-register descriptor over `FPGA_ILSR6`, and `init_se7721_IRQ()` which also adjusts `PPCR` before registering the controller and setting IRQ priority. Dependencies/integration: machine vector hooks here. Risks/study: only the PCMCIA/CF path is surfaced; PPCR modification is part of IRQ muxing, not generic pin setup.

## `sources/bpf-next/arch/sh/boards/mach-se/7721/setup.c`
Purpose: basic SE7721 device registration for heartbeat and CF IDE plus USB-related port setup. Important symbols: `se7721_devices_setup()` invokes `mrshpc_setup_windows()`, and `se7721_setup()` writes several port-control registers for USB and bus selection. Dependencies/integration: tied to `init_se7721_IRQ()`. Risks/study: direct port writes in `se7721_setup()` are opaque but necessary for peripheral visibility.

## `sources/bpf-next/arch/sh/boards/mach-se/7722/Makefile`
Purpose: build rules for SolutionEngine 7722. Important configuration: always links `setup.o` and `irq.o`. Integration role: basic pairing. Risks/study: none beyond the IRQ-domain dependency.

## `sources/bpf-next/arch/sh/boards/mach-se/7722/irq.c`
Purpose: FPGA IRQ-domain setup for SE7722 with two chained parent IRQs. Important symbols: remapped `se7722_irq_regs`, linear `se7722_irq_domain`, generic-chip creation on `IRQ01_MASK_REG`, and chained demux on CPU `IRQ0` and `IRQ1`. Dependencies/integration: `setup.c` uses `irq_find_mapping()` on the exported domain to fill Ethernet and MRSHPC resource IRQs. Risks/study: like SE7343, device setup depends on the domain being ready before `device_initcall` consumers run.

## `sources/bpf-next/arch/sh/boards/mach-se/7722/setup.c`
Purpose: SE7722 device inventory for heartbeat, Ethernet, CF IDE, and keypad, plus port/pin initialization. Important symbols: platform devices with IRQs filled dynamically from `se7722_irq_domain`, `sh_keysc_info` defining a 30-key matrix, and `se7722_setup()` which programs many port-selection/HIZ registers for FPGA, LCDC, SIOF1, and KEYSC. Dependencies/integration: depends on `mrshpc_setup_windows()` and the IRQ domain from `irq.c`. Risks/study: multiple subsystems are pinmux-coupled here; keypad and LCDC especially depend on matching port-selection writes.

## `sources/bpf-next/arch/sh/boards/mach-se/7724/Makefile`
Purpose: build rules for SolutionEngine 7724. Important configuration: always links `setup.o`, `irq.o`, and `sdram.o`. Integration role: suspend support is mandatory alongside board/device init. Risks/study: the presence of `sdram.o` signals that this board uses board-specific resume code similar to other SH7724 boards.

## `sources/bpf-next/arch/sh/boards/mach-se/7724/irq.c`
Purpose: custom FPGA IRQ allocation and chained demux for SE7724. Important symbols: `struct fpga_irq`, helper `fpga2irq()` / `get_fpga_irq()`, simple `irq_chip` mask/unmask methods that edit FPGA mask registers, `se7724_irq_demux()` that walks set bits in status registers, and `init_se7724_IRQ()` which allocates a block of Linux IRQ descriptors and chains CPU `IRQ0/1/2`. Dependencies/integration: unlike the domain-based boards, it allocates fixed descriptors at `SE7724_FPGA_IRQ_BASE`. Risks/study: this is older/manual IRQ-space management; descriptor allocation failure aborts FPGA IRQ exposure entirely.

## `sources/bpf-next/arch/sh/boards/mach-se/7724/sdram.S`
Purpose: SDRAM suspend/resume blob for MS7724SE. Important symbols: `ms7724se_sdram_enter_*` / `leave_*`; reset-standby resume additionally reprograms CPG clocks (`PLLCR`, `FRQCRA`, `LSTATS`) before full DBSC reinitialization. Dependencies/integration: registered from `setup.c` through `sh_mobile_register_self_refresh()`. Risks/study: compared with other SH7724 boards, this path adds clock-controller restoration before DRAM restart, so studying resume issues must include both CPG and DBSC state.

## `sources/bpf-next/arch/sh/boards/mach-se/7724/setup.c`
Purpose: large MS7724SE board-integration file covering Ethernet (SMC91x and SH-Eth), LCDC, CEU0/1, FSI audio, NOR flash, KEYSC, USB host/gadget, SDHI, IrDA, VOU, I2C codec, self-refresh, and CEU reserved memory. Important symbols/configuration: many `platform_device` definitions, EEPROM-based `sh_eth_init()` MAC loading, switch-controlled display-mode selection via `SW4140`, `devices_setup()` handling reset-release and extensive pinmux/clock setup, and `ms7724se_mv_mem_reserve()` reserving separate CEU buffers. Dependencies/integration: SH7724 clock/pinmux, regulator framework, memblock, DMA coherent memory, and both `arch_initcall` and `device_initcall`. Risks/study: this is a high-coupling board file with DIP-switch-dependent display configuration, raw FPGA reset sequencing, and many peripherals sharing port-mux state.

## `sources/bpf-next/arch/sh/boards/mach-se/7751/Makefile`
Purpose: build rules for SolutionEngine 7751. Important configuration: always links `setup.o` and `irq.o`. Integration role: simple legacy board-support pair. Risks/study: none notable.

## `sources/bpf-next/arch/sh/boards/mach-se/7751/irq.c`
Purpose: minimal IPR registration for SE7751. Important symbols: a single `ipr_irq_table[]` entry and `init_7751se_IRQ()` calling `register_ipr_controller()`. Dependencies/integration: machine vector from `setup.c` uses this. Risks/study: only one explicit IRQ is surfaced in the visible table, so support here is intentionally sparse.

## `sources/bpf-next/arch/sh/boards/mach-se/7751/setup.c`
Purpose: heartbeat-only platform registration for the 7751 SolutionEngine. Important symbols: heartbeat bit positions/data/resources, `se7751_devices_setup()`, and `mv_7751se` with `mv_init_irq`. Dependencies/integration: no broader device inventory is shown. Risks/study: this is essentially a minimal board identity + LED support file.

## `sources/bpf-next/arch/sh/boards/mach-se/7780/Makefile`
Purpose: build rules for SolutionEngine 7780. Important configuration: always links `setup.o` and `irq.o`. Integration role: standard pair. Risks/study: none notable.

## `sources/bpf-next/arch/sh/boards/mach-se/7780/irq.c`
Purpose: FPGA interrupt and PCI interrupt-routing setup for SE7780. Important symbols: `init_se7780_IRQ()` unmasks FPGA interrupt registers, explicitly masks SM501, programs `FPGA_INTSEL1/2/3`, enables IRQ-mode handlers with `plat_irq_setup_pins(IRQ_MODE_IRQ)`, sets low-level detection in `INTC_ICR1`, and initializes `FPGA_PCI_INTSEL1/2`. Dependencies/integration: machine vector uses this as the board IRQ entry point. Risks/study: this file programs both peripheral and PCI slot interrupt routing; comments document the intended slot-to-INTA/B/C/D topology.

## `sources/bpf-next/arch/sh/boards/mach-se/7780/setup.c`
Purpose: SE7780 board setup, heartbeat/SMC91x device registration, LED banner output, GPIO muxing, and iVDR power-on. Important symbols: LED display writes spelling “SH-Linux”, `FPGA_REQSEL` programming for PCI REQ/GNT routing, and GPIO register writes (`GPIO_PECR`, `GPIO_PHCR`, `GPIO_PMSELR`). Dependencies/integration: paired with the IRQ setup file and generic `smc91x`/heartbeat drivers. Risks/study: visible functionality is mostly hardware routing and status display; misconfigured request/grant mapping would affect downstream PCI devices.

## `sources/bpf-next/arch/sh/boards/mach-se/Makefile`
Purpose: top-level build dispatcher for SolutionEngine variants. Important configuration: selects subdirectories or `board-se7619.o` based on `CONFIG_SH_*_SOLUTION_ENGINE`. Integration role: root fanout for all `mach-se/*` board slices. Risks/study: this file is the map from Kconfig platform choice to a specific board subtree.

## `sources/bpf-next/arch/sh/boards/mach-se/board-se7619.c`
Purpose: minimal machine-vector definition for SH7619 SolutionEngine. Important symbols: `se7619_mode_pins()` returns `MODE_PIN2 | MODE_PIN0`, and `mv_se` only sets machine name and mode-pin callback. Dependencies/integration: no devices or IRQs are defined here. Risks/study: this board support is intentionally tiny in the provided slice.

## `sources/bpf-next/arch/sh/boards/mach-sh03/Makefile`
Purpose: build rules for SH03. Important configuration: always links `setup.o`, and conditionally adds `rtc.o` under `CONFIG_RTC_DRV_GENERIC`. Integration role: RTC support is optional and decoupled from core board setup. Risks/study: storage/heartbeat init exists regardless of RTC driver selection.

## `sources/bpf-next/arch/sh/boards/mach-sh03/rtc.c`
Purpose: on-board SH03 RTC driver that exposes a discrete BCD-style RTC through `rtc-generic`. Important symbols: per-digit MMIO addresses, `sh03_rtc_gettimeofday()` with spinlock and stability retry, invalid-date reset logic forcing `1 Jan 2000`, `set_rtc_mmss()` updating only minutes/seconds with half-hour-timezone adjustment, and `rtc_generic_ops` registered at `arch_initcall`. Dependencies/integration: raw byte MMIO, RTC core, spinlock protection, platform device registration. Risks/study: set-time support is partial by design, and invalid RTC contents are silently rewritten during reads.

## `sources/bpf-next/arch/sh/boards/mach-sh03/setup.c`
Purpose: SH03 machine-vector, IRQ pin setup, heartbeat registration, and CF IDE resource remapping. Important symbols: `init_sh03_IRQ()` selecting `IRQ_MODE_IRQ`, `sh03_devices_setup()` remapping Area5 I/O and adjusting CF resource bases, and `mv_sh03`. Dependencies/integration: `pata_platform`, heartbeat, and optional RTC file live alongside this. Risks/study: like other PCC-based boards, CF access depends on a successful protected I/O remap.

## `sources/bpf-next/arch/sh/boards/mach-sh7763rdp/Makefile`
Purpose: build rules for SH7763RDP. Important configuration: always links `setup.o` and `irq.o`. Integration role: minimal board pair. Risks/study: none notable.

## `sources/bpf-next/arch/sh/boards/mach-sh7763rdp/irq.c`
Purpose: enable selected interrupt sources on SH7763RDP. Important symbols: raw INTC priority/mask registers and `init_sh7763rdp_IRQ()` enabling GPIO, USBH, GETHER, and DMAC-related interrupt bits. Dependencies/integration: machine vector uses this IRQ initializer. Risks/study: this file does not define full routing tables; it mainly unmasks and prioritizes SoC interrupt groups.

## `sources/bpf-next/arch/sh/boards/mach-sh7763rdp/setup.c`
Purpose: SH7763RDP platform inventory for NOR flash, SH-Ether, and LCDC plus board-level port setup. Important symbols: flash partitions, `sh7763_eth_pdata`, `sh7760fb_platdata`, `sh7763rdp_setup()` selecting board variant by CPLD ID, forcing USB host mode, configuring LCD/HAC/Ether/MMC-related ports, and `sh7763rdp_devices_setup()`. Dependencies/integration: machine vector ties in `init_sh7763rdp_IRQ`; devices rely on generic `physmap-flash`, `sh7763-gether`, and `sh7760-lcdc`. Risks/study: repeated raw port writes encode the board’s mux topology; SH-Ether uses a shared interrupt event for multiple internal causes.

## `sources/bpf-next/arch/sh/boards/mach-x3proto/Makefile`
Purpose: build rules for the SH-X3 prototype baseboard. Important configuration: always links `setup.o` and `ilsel.o`; optionally links `gpio.o` under `CONFIG_GPIOLIB`. Integration role: GPIO support is modular on top of baseboard interrupt-selection support. Risks/study: `ilsel.o` is referenced here but not included in the prompt, so only the GPIO side is visible.

## `sources/bpf-next/arch/sh/boards/mach-x3proto/gpio.c`
Purpose: baseboard GPIO input and GPIO-to-IRQ bridge for SH-X3 prototype hardware using key-controller registers. Important symbols: `x3proto_gpio_chip` with input-only semantics, `x3proto_irq_domain`, `x3proto_gpio_irq_handler()` demuxing `KEYDETR` bits into domain IRQs, and `x3proto_gpio_setup()` enabling an interrupt line through `ilsel_enable(ILSEL_KEY)`, registering the chip/domain, and attaching a chained handler. Dependencies/integration: relies on the baseboard interrupt-selector API (`ilsel_*`), generic GPIO and IRQ-domain frameworks, and raw key-controller MMIO regs. Risks/study: GPIOs are implemented as interrupt-capable key-detect lines, not general-purpose bidirectional pins; init rollback paths are present but lightly checked.
