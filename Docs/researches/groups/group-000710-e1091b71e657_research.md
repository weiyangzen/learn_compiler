## `sources/bpf-next/arch/arm/mach-s3c/irqs-s3c64xx.h`
- Purpose: static IRQ namespace for S3C64XX; defines VIC offsets, `IRQ_VIC0_BASE`/`IRQ_VIC1_BASE`, per-source IRQ macros, linear external IRQs via `S3C_EINT(x)`, grouped GPIO IRQ ranges, and terminal counts like `IRQ_BOARD_START`/`S3C64XX_NR_IRQS`.
- Dependencies/integration: used by board files, DMA, PM, and IRQ init to bind hardware lines to Linux IRQ numbers. Risks: several aliases share lines (`IRQ_S3C6410_IIC1` vs `IRQ_CAMIF_MC`, `IRQ_HSMMC2`=`IRQ_SPI1`, `IRQ_TC`=`IRQ_PENDN`), so callers must not assume uniqueness; group-base arithmetic is fragile if counts change.

## `sources/bpf-next/arch/arm/mach-s3c/irqs.h`
- Purpose: SoC-selector shim that currently just includes `irqs-s3c64xx.h`.
- Dependencies/integration: lets local code include a generic header while binding to S3C64XX-specific IRQ layout. Study note: this pattern repeats for several wrappers in this subtree.

## `sources/bpf-next/arch/arm/mach-s3c/keypad.h`
- Purpose: board/platform keypad interface; exposes `samsung_keypad_set_platdata()` and arch GPIO hook `samsung_keypad_cfg_gpio()`, and imports `struct samsung_keypad_platdata`.
- Dependencies/integration: board code fills keypad matrix metadata here, while SoC code implements GPIO muxing. Risk: comments say platform data is copied, so call sites can use `__initdata`, but GPIO setup remains architecture-owned and must match row/col wiring.

## `sources/bpf-next/arch/arm/mach-s3c/mach-crag6410-module.c`
- Purpose: probe-time expansion-module enumerator for Cragganmore/Speyside ecosystem; declares many codec-specific `spi_board_info`, `i2c_board_info`, GPIO lookup tables, and platform-data blocks, then maps module ID/revision to those assets via `gf_mods[]`.
- Dependencies/integration: depends on I2C SMBus ID byte reads, WM831x IRQ base constants from `crag6410.h`, IRQ macros like `S3C_EINT(4)`, and gpiod lookup infrastructure. `wlf_gf_module_probe()` registers secondary codec devices and lookup tables dynamically. Risks: probe unconditionally adds some global GPIO tables before ID match, module matching uses sentinel values `0xff` and `-1` in `u8 rev` fields, and registration errors are mostly logged rather than unwound.

## `sources/bpf-next/arch/arm/mach-s3c/mach-crag6410.c`
- Purpose: non-DT machine description for Wolfson Cragganmore 6410; sets UART, LCD, keypad, GPIO keys, DM9000, MMC, I2C, SPI chip-select mapping, PMIC/regulator topology, LED GPIO expander, backlight, and device registration.
- Dependencies/integration: ties together Samsung core devices (`s3c_device_*`), WM831x PMICs, board-local GPIOs, `samsung_keypad_set_platdata()`, `s3c64xx_spi0_set_platdata()`, and `s3c64xx_pm_init()`. Risks: heavy hard-coded GPIO/resource wiring, many `gpio_request()` calls ignore failures, duplicate supply naming is intentional but brittle, and this path only applies to legacy board-file boot via `MACHINE_START`.

## `sources/bpf-next/arch/arm/mach-s3c/mach-s3c64xx-dt.c`
- Purpose: DT machine descriptor for S3C64XX; installs a minimal system-controller mapping and asserts the detected SoC is S3C64XX.
- Dependencies/integration: uses `debug_ll_io_init()`, `iotable_init()`, `s3c64xx_init_cpu()`, and `DT_MACHINE_START` with compat strings for `samsung,s3c6400`/`samsung,s3c6410`. Risk: only maps SYSCON here, so legacy drivers still depending on static mappings outside this set must arrange their own mapping elsewhere.

## `sources/bpf-next/arch/arm/mach-s3c/map-base.h`
- Purpose: base virtual-address layout for Samsung platform static mappings rooted at `S3C_ADDR_BASE` (`0xF6000000`); defines `S3C_VA_IRQ`, `S3C_VA_SYS`, `S3C_VA_MEM`, `S3C_VA_TIMER`, `S3C_VA_WATCHDOG`, `S3C_VA_UART`, and `S3C_ADDR_CPU()`.
- Dependencies/integration: consumed by all register and map headers to build fixed VA macros. Risk: this is ABI-like for in-tree low-level code and assembly; moving these addresses would ripple through debug/sleep/early boot assumptions.

## `sources/bpf-next/arch/arm/mach-s3c/map-s3c.h`
- Purpose: S3C64XX/S5P extension of base VA layout; defines CPU-specific virtual regions for GPIO, modem, and USB HS PHY.
- Dependencies/integration: includes `map.h` and `map-s5p.h`, so it sits in the middle of the map-header stack. Study note: comments highlight the need to preserve physical/virtual offsets for early 1:1 assumptions.

## `sources/bpf-next/arch/arm/mach-s3c/map-s3c64xx.h`
- Purpose: physical address catalog for S3C64XX peripherals and external chip-select regions, plus compatibility aliases (`S3C_PA_*`, `SAMSUNG_PA_*`) and UART VA derivation macros.
- Dependencies/integration: foundational for board resources, low-level IO tables, DMA, MMC, USB PHY, framebuffer, and IRQ setup. Risks: mixed legacy aliases can obscure which block is really referenced, and comments note shared register regions (`ONENAND1` vs NAND) depending on POP version.

## `sources/bpf-next/arch/arm/mach-s3c/map-s5p.h`
- Purpose: defines VIC virtual-address helpers `VA_VIC(x)` and includes `map-s3c.h`.
- Dependencies/integration: used by S3C64XX IRQ init to statically map two ARM VIC blocks. Study note: despite the filename, it is reused by this S3C64XX codepath.

## `sources/bpf-next/arch/arm/mach-s3c/map.h`
- Purpose: thin wrapper selecting `map-s3c64xx.h`.
- Dependencies/integration: local code includes this generic name to bind to the active SoC map set.

## `sources/bpf-next/arch/arm/mach-s3c/pl080.c`
- Purpose: registers PL080 DMA controllers and their static channel/slave routing for non-DT S3C64XX systems; exports `s3c64xx_dma0_plat_data` and `s3c64xx_dma1_plat_data`.
- Dependencies/integration: depends on AMBA PL08x APIs, IRQ IDs (`IRQ_DMA0/1`), `S3C64XX_SDMA_SEL`, and device-name strings matching UART/I2S/SPI/PCM drivers. Risks: channel selection is trivial (`min_signal` only), names are string-coupled across subsystems, and DT boot bypasses AMBA registration after still forcing `S3C64XX_SDMA_SEL` to DMA mode.

## `sources/bpf-next/arch/arm/mach-s3c/platformdata.c`
- Purpose: helper routines for copying board platform data into platform devices; `s3c_set_platdata()` does `kmemdup`, and `s3c_sdhci_set_platdata()` overlays caller-supplied SDHCI fields onto defaults.
- Dependencies/integration: used by board files and SDHCI wrappers in this subtree. Risk: `s3c_sdhci_set_platdata()` is merge-style rather than replace-style, so unset fields preserve defaults and bitfields OR into existing caps.

## `sources/bpf-next/arch/arm/mach-s3c/pm-common.c`
- Purpose: generic PM save/restore loops over `struct sleep_save` arrays, with normal and “core” restore variants.
- Dependencies/integration: used by SoC PM code to preserve registers across suspend. Risk: `s3c_pm_do_restore()` logs live register contents before writing, while `_core` intentionally avoids side effects and should remain minimal.

## `sources/bpf-next/arch/arm/mach-s3c/pm-common.h`
- Purpose: declares `struct sleep_save`, `SAVE_ITEM(x)`, and common PM helper prototypes.
- Dependencies/integration: shared contract between PM implementation files and SoC-specific save lists. Study note: `reg` is typed as `void __iomem *`, so save lists are register-address tables, not offsets.

## `sources/bpf-next/arch/arm/mach-s3c/pm-core-s3c64xx.h`
- Purpose: S3C64XX-specific inline PM hooks used by the common suspend flow; handles EINT pending clear, sleep GPIO mode enable/disable, and wakeup-allow masks.
- Dependencies/integration: relies on GPIO and clock register macros from `regs-gpio.h`, `regs-clock.h`, and `map.h`. Risks: most hooks are empty stubs, so behavior is driven by a few registers only; wake-allow macros are compile-time broad masks, not runtime policy.

## `sources/bpf-next/arch/arm/mach-s3c/pm-core.h`
- Purpose: wrapper selecting `pm-core-s3c64xx.h`.
- Dependencies/integration: lets common PM code include a generic header name.

## `sources/bpf-next/arch/arm/mach-s3c/pm-gpio.c`
- Purpose: suspend/resume preservation for Samsung GPIO banks with 1-bit, 2-bit, and S3C64XX-only 4-bit configuration models; exports `samsung_gpio_pm_{1bit,2bit,4bit}` and global save/restore walkers.
- Dependencies/integration: works with `struct samsung_gpio_chip`, per-chip `pm` ops, and global chip discovery via `samsung_gpiolib_getchip()`. Risks: resume logic is carefully ordered to avoid pin glitches; any bank model mismatch or incorrect `ngpio`/base layout corrupts restoration.

## `sources/bpf-next/arch/arm/mach-s3c/pm-s3c64xx.c`
- Purpose: S3C64XX PM backend covering power domains, core save lists, wake-mask programming, suspend entry, and PM init hooks.
- Dependencies/integration: uses generic PM helpers, wake-mask sync, SYSCON/GPIO/MODEM register definitions, and generic PM domains (`pm_genpd_init`). Risks: power-domain on polling busy-loops with fixed retry count, wake IRQ table contains duplicated `MSM` disable entry, and only some domains expose status bits.

## `sources/bpf-next/arch/arm/mach-s3c/pm.c`
- Purpose: common Samsung suspend-to-RAM flow for legacy S3C machines; owns wake-mask globals, external-EINT wake toggling, `platform_suspend_ops`, and the high-level enter/restore sequence.
- Dependencies/integration: delegates to SoC hooks from `pm-core.h`, UART save/restore from external PM support, GPIO save/restore, and `cpu_suspend()`. Risks: non-DT mode refuses suspend if no wake sources are enabled, but DT mode skips that guard and GPIO save/restore path entirely.

## `sources/bpf-next/arch/arm/mach-s3c/pm.h`
- Purpose: public PM declarations for this subtree, with `CONFIG_SAMSUNG_PM`/`CONFIG_PM_SLEEP`/`CONFIG_GPIO_SAMSUNG` stubs.
- Dependencies/integration: included by board, core, and helper files; centralizes wake-mask globals, CPU suspend hooks, and GPIO/core PM entry points. Study note: comment says `s3c_irq_wake` is from `sleep.S`, but only its declaration is visible here.

## `sources/bpf-next/arch/arm/mach-s3c/pwm-core.h`
- Purpose: small wrapper exposing `samsung_pwm_set_platdata()` when Samsung PWM device support is enabled.
- Dependencies/integration: used by `s3c64xx.c` to publish timer/PWM variant metadata. Risk: silently compiles to a no-op without `CONFIG_SAMSUNG_DEV_PWM`.

## `sources/bpf-next/arch/arm/mach-s3c/regs-clock-s3c64xx.h`
- Purpose: partial S3C64XX clock/SYSCON register and bit definitions, especially `S3C_PCLK_GATE`, `S3C6410_CLK_SRC2`, `S3C_MEM_SYS_CFG`, and UART PCLK bits.
- Dependencies/integration: used by low-level init/PM code and any legacy users still expecting these macros. Study note: header comments explicitly mark this as a transitional “FIXME” set, not a complete clock API.

## `sources/bpf-next/arch/arm/mach-s3c/regs-clock.h`
- Purpose: wrapper selecting `regs-clock-s3c64xx.h`.
- Dependencies/integration: generic include point for local S3C clock-register users.

## `sources/bpf-next/arch/arm/mach-s3c/regs-gpio-memport-s3c64xx.h`
- Purpose: defines S3C64XX memory-port GPIO sleep/drive registers such as `MEM0CONSTOP`, `MEM0CONSLP*`, and `MEM*DRVCON`.
- Dependencies/integration: PM save lists in `pm-s3c64xx.c` persist these over suspend. Risk: these are raw register macros only; meaning depends on board memory wiring.

## `sources/bpf-next/arch/arm/mach-s3c/regs-gpio-s3c64xx.h`
- Purpose: full S3C64XX GPIO/SPCON/external-interrupt/sleep register map and bitfields, including bank base addresses, EINT control/pending/mask registers, and sleep-mode controls like `S3C64XX_SLPEN`.
- Dependencies/integration: used across GPIO config, IRQ demux/type programming, PM, keypad/MMC/LCD setup, and sleep assembly. Risks: direct register programming is pervasive, so misusing a bank offset or sleep bit can break muxing or wake behavior globally.

## `sources/bpf-next/arch/arm/mach-s3c/regs-gpio.h`
- Purpose: wrapper selecting `regs-gpio-s3c64xx.h`.
- Dependencies/integration: generic include point for GPIO register consumers.

## `sources/bpf-next/arch/arm/mach-s3c/regs-irq-s3c64xx.h`
- Purpose: empty placeholder header for S3C64XX IRQ register definitions.
- Dependencies/integration: included via `regs-irq.h` to satisfy source compatibility. Study note: actual IRQ controller handling here uses ARM VIC APIs and GPIO EINT registers instead of local definitions.

## `sources/bpf-next/arch/arm/mach-s3c/regs-irq.h`
- Purpose: wrapper selecting the empty `regs-irq-s3c64xx.h`.
- Dependencies/integration: keeps include sites uniform even though this SoC has no extra local IRQ-register macros here.

## `sources/bpf-next/arch/arm/mach-s3c/regs-irqtype.h`
- Purpose: common external-interrupt trigger encoding constants (`LOWLEV`, `HILEV`, `FALLEDGE`, `RISEEDGE`, `BOTHEDGE`).
- Dependencies/integration: `s3c64xx.c` translates Linux IRQ types into these encoded field values for EINT control registers. Risk: numeric encodings are hardware-specific and not Linux IRQ type values themselves.

## `sources/bpf-next/arch/arm/mach-s3c/regs-modem-s3c64xx.h`
- Purpose: defines modem-block register addresses and a couple of control bits like `MIFPCON_INT2M_LEVEL` and `MIFPCON_LCD_BYPASS`.
- Dependencies/integration: PM save lists preserve `S3C64XX_MODEM_MIFPCON`; generic IO mapping also reserves `S3C64XX_VA_MODEM`. Study note: only a small subset is used in visible code.

## `sources/bpf-next/arch/arm/mach-s3c/regs-sys-s3c64xx.h`
- Purpose: defines SYSCON register macros for AHB configuration, SDMA selection, and `OTHERS` bitfields.
- Dependencies/integration: consumed by DMA init and USB PHY setup. Risk: these are raw register-level side effects shared across subsystems, so sequencing matters.

## `sources/bpf-next/arch/arm/mach-s3c/regs-syscon-power-s3c64xx.h`
- Purpose: power/sleep SYSCON register map for S3C64XX, including wake masks, WFI mode selection, domain enable/status bits, wakeup status, and INFORM scratch registers.
- Dependencies/integration: core of suspend/resume and PM-domain logic in `pm-s3c64xx.c`. Risks: masks are “disable” polarity for many wake bits, so callers must reason inversely; `INFORM0` doubles as resume-vector handoff ABI with bootloader/resume code.

## `sources/bpf-next/arch/arm/mach-s3c/regs-usb-hsotg-phy-s3c64xx.h`
- Purpose: S3C64XX USB HS OTG PHY register/bit definitions (`S3C_PHYPWR`, `S3C_PHYCLK`, `S3C_RSTCON`, `S3C_PHYTUNE`).
- Dependencies/integration: used by `setup-usb-phy-s3c64xx.c` to power, clock, and reset the device PHY. Risk: this is low-level PHY sequencing; wrong clock select or powerdown bits can brick OTG until reset.

## `sources/bpf-next/arch/arm/mach-s3c/s3c6410.c`
- Purpose: S3C6410 CPU-specific legacy non-DT setup; assigns SDHCI defaults, renames I2C controllers to s3c2440-compatible names, initializes IRQ validity masks, and registers a subsystem/device.
- Dependencies/integration: called through `cpu_ids[]` in `s3c64xx.c`; gated out when DT is populated. Risks: code is legacy-only, and `s3c6410_init_irq()` hard-codes VIC0 missing IRQ7.

## `sources/bpf-next/arch/arm/mach-s3c/s3c64xx.c`
- Purpose: common S3C64XX legacy machine support: static IO mappings, CPU table, timer/PWM clocksource setup, IRQ/VIC init, external-EINT IRQ chip + chained demux, and subsystem registration.
- Dependencies/integration: central glue for board files, using `map.h`, `irqs.h`, GPIO config APIs, Samsung clock init, and ARM VIC. Risks: EINT setup is disabled under DT because pinctrl takes over; IRQ chip stores bitmasks in `irq_data->chip_data` as cast pointers, and the file is explicitly deprecated via `#pragma message`.

## `sources/bpf-next/arch/arm/mach-s3c/s3c64xx.h`
- Purpose: public header for common S3C64XX entry points, conditional CPU hooks, exported PL080 platform data, and timer-mode enum.
- Dependencies/integration: shared by DT/legacy init, board files, and helper setup code. Study note: many declarations are compile-time stubs depending on config symbols.

## `sources/bpf-next/arch/arm/mach-s3c/sdhci.h`
- Purpose: SDHCI platform-data API for Samsung boards; declares copy helpers, per-controller set functions, default platdata objects, GPIO setup hooks, and default-assignment helpers for S3C64XX.
- Dependencies/integration: board files call the set functions, CPU init code seeds `cfg_gpio`, and drivers consume the resulting device names/caps. Risks: helpers are config-gated and no-op when support is absent; `s3c_sdhci_setname()` mutates global platform-device names by integer ID.

## `sources/bpf-next/arch/arm/mach-s3c/setup-fb-24bpp-s3c64xx.c`
- Purpose: configures LCD data pins for 24bpp mode by muxing GPI[0..15] and GPJ[0..11] to special function 2.
- Dependencies/integration: board LCD platdata points `.setup_gpio` at `s3c64xx_fb_gpio_setup_24bpp()`. Risk: assumes this exact pinout and does not touch timing/power.

## `sources/bpf-next/arch/arm/mach-s3c/setup-i2c0-s3c64xx.c`
- Purpose: SoC-level GPIO mux helper for I2C bus 0, mapping `GPB(5..6)` to SFN2 with pull-ups.
- Dependencies/integration: invoked by the Samsung I2C platform path via declared callback type. Study note: this file purposely avoids needing full `platform_device` contents.

## `sources/bpf-next/arch/arm/mach-s3c/setup-i2c1-s3c64xx.c`
- Purpose: GPIO mux helper for I2C bus 1, mapping `GPB(2..3)` to SFN6 with pull-ups.
- Dependencies/integration: same role as I2C0 helper but for the second controller. Risk: alternate function number differs from bus 0.

## `sources/bpf-next/arch/arm/mach-s3c/setup-keypad-s3c64xx.c`
- Purpose: architecture implementation of `samsung_keypad_cfg_gpio()`, muxing row pins on `GPK(8+)` and column pins on `GPL(0+)` to SFN3.
- Dependencies/integration: called by generic Samsung keypad registration after board supplies row/column counts. Risk: assumes contiguous rows/cols and no pulls.

## `sources/bpf-next/arch/arm/mach-s3c/setup-sdhci-gpio-s3c64xx.c`
- Purpose: GPIO setup callbacks for HSMMC0/1/2; configures bus pins and, for internal card-detect modes, muxes/pulls CD lines.
- Dependencies/integration: these callbacks are wired into default platdata via `sdhci.h` helpers and consumed by SDHCI device setup. Risks: bus1 internal-CD handling uses `GPG(6)` with SFN3 rather than GPH, which is easy to misread; width argument directly changes pin-range size.

## `sources/bpf-next/arch/arm/mach-s3c/setup-spi-s3c64xx.c`
- Purpose: SPI0 GPIO mux helper under `CONFIG_S3C64XX_DEV_SPI0`, mapping `GPC(0..2)` to SFN2 with pull-ups.
- Dependencies/integration: intended for Samsung SPI platform code via `spi-s3c64xx.h`. Study note: only SPI0 is visible here.

## `sources/bpf-next/arch/arm/mach-s3c/setup-usb-phy-s3c64xx.c`
- Purpose: USB device-PHY bring-up/teardown for S3C64XX, including reference-clock selection from `xusbxti`, PHY power sequencing, resets, and `OTHERS.USBMASK` handling.
- Dependencies/integration: exported through `usb-phy.h`; depends on SYSCON and PHY register macros plus Linux clk API. Risks: only `USB_PHY_TYPE_DEVICE` is supported; host type returns `-EINVAL`, and clock selection silently falls back to 48 MHz.

## `sources/bpf-next/arch/arm/mach-s3c/sleep-s3c64xx.S`
- Purpose: low-level resume entry image for S3C64XX suspend, beginning with magic word `0x2bedf00d` and exporting `s3c_cpu_resume`.
- Dependencies/integration: consumed by bootloader/resume handoff through `INFORM0`; includes `map.h` and overrides `S3C64XX_VA_GPIO` for MMU-off context. Risk: this path assumes caches/MMU are off and branches directly into generic `cpu_resume`.

## `sources/bpf-next/arch/arm/mach-s3c/usb-phy.h`
- Purpose: simple declarations for `s3c_usb_phy_init()` and `s3c_usb_phy_exit()`.
- Dependencies/integration: shared contract between SoC PHY implementation and platform users.

## `sources/bpf-next/arch/arm/mach-s3c/wakeup-mask.c`
- Purpose: synchronizes Linux IRQ wake-enable state into a hardware wake-mask register using a descriptor table.
- Dependencies/integration: used by `s3c64xx_pm_prepare()` with `wake_irqs[]`; depends on `irq_get_irq_data()` and `irqd_is_wakeup_set()`. Risks: directly peeks at IRQ core state, treats `NO_WAKEUP_IRQ` as unconditional mask, and logs before writing.

## `sources/bpf-next/arch/arm/mach-s3c/wakeup-mask.h`
- Purpose: defines `NO_WAKEUP_IRQ`, `struct samsung_wakeup_mask`, and the sync helper prototype.
- Dependencies/integration: shared between PM backend and wake-mask helper. Study note: include guard ends with `__file__`, not `__FILE__`; guard still works because it is just a macro name.

## `sources/bpf-next/arch/arm/mach-s5pv210/Kconfig`
- Purpose: Kconfig entry for S5PV210/S5PC110 support under `ARCH_MULTI_V7`, selecting VIC, Samsung PWM clocksource, common clock, gpiolib, pinctrl, and SoC support.
- Dependencies/integration: `CPU_S5PV210` auto-enables ARM AMBA and PL330 DMA when DMADEVICES is enabled. Risk: platform availability is entirely config-gated here.

## `sources/bpf-next/arch/arm/mach-s5pv210/Makefile`
- Purpose: build rules for S5PV210 machine code; always builds `s5pv210.o` and conditionally PM/sleep objects under `CONFIG_PM_SLEEP`.
- Dependencies/integration: ties Kconfig PM selection to object inclusion.

## `sources/bpf-next/arch/arm/mach-s5pv210/common.h`
- Purpose: minimal common header for S5PV210, declaring `s5pv210_cpu_resume()` and `s5pv210_pm_init()` with a PM-disabled stub.
- Dependencies/integration: used by `pm.c` and `s5pv210.c`.

## `sources/bpf-next/arch/arm/mach-s5pv210/pm.c`
- Purpose: S5PV210 suspend implementation with local save/restore helpers, wake-mask handling, WFI sleep entry, syscore late-restore for preserved registers, and suspend-ops registration.
- Dependencies/integration: uses `regs-clock.h` for all power registers and common Samsung PM helper/debug APIs from `linux/soc/samsung/s3c-pm.h`. Risks: only one core register (`S5P_MDNIE_SEL`) is explicitly saved here, VIC wake support is marked TODO, and no-wakeup detection relies on both internal and EINT masks being all ones.

## `sources/bpf-next/arch/arm/mach-s5pv210/regs-clock.h`
- Purpose: large S5PV210 clock/power register map, including PLL, mux/divider, gate, reset, and suspend/wakeup registers plus many bitfields.
- Dependencies/integration: foundational for `pm.c` and DT restart/init code. Risk: this is the hardware contract for several critical paths; polarity and field positions matter.

## `sources/bpf-next/arch/arm/mach-s5pv210/s5pv210.c`
- Purpose: DT-only machine descriptor for S5PC110/S5PV210; scans flat DT early to map the clock/SYSCON region, provides restart via `S5P_SWRESET`, and registers cpufreq + PM late.
- Dependencies/integration: depends on a `samsung,s5pv210-clock` node with a `reg` property and uses `DT_MACHINE_START`. Risks: `s5pv210_fdt_map_sys()` expects a 2-cell property sized like `unsigned long * 2`, and maps `length = reg[1] - 1`, so correctness depends on DT formatting.

## `sources/bpf-next/arch/arm/mach-s5pv210/sleep.S`
- Purpose: tiny S5PV210 resume stub with the same magic word `0x2bedf00d` and exported `s5pv210_cpu_resume`.
- Dependencies/integration: bootloader/resume trampoline into generic `cpu_resume`. Study note: simpler than S3C64XX; no local register setup before branch.

## `sources/bpf-next/arch/arm/mach-sa1100/Kconfig`
- Purpose: Kconfig menu for SA11x0 machines and optional board/support drivers (`ASSABET`, `COLLIE`, `H3600`, `JORNADA720`, generic SSP, etc.).
- Dependencies/integration: board options select specific helpers like `GPIO_REG`, `HTC_EGPIO`, `SHARP_LOCOMO`, `SA1111`, and regulator support. Risk: platform feature set is highly board-fragmented through config.

## `sources/bpf-next/arch/arm/mach-sa1100/Makefile`
- Purpose: build rules for SA1100 support, with common objects (`clock.o`, `generic.o`), per-board objects, PM objects, and optional SSP support.
- Dependencies/integration: mirrors Kconfig board selections to object inclusion.

## `sources/bpf-next/arch/arm/mach-sa1100/assabet.c`
- Purpose: full Assabet board file: board-control-register GPIO backend, codec/video reset handling, ADV7171 bit-banged writes, flash partitions, MCP/UCB1x00/LCD setup, fixed regulator and GPIO lookup tables, serial quirks, early SCR probing, IO maps, and `MACHINE_START`.
- Dependencies/integration: heavily depends on SA1100 raw GPIO/clock registers, board-specific BCR macros, SA11x0 generic registration helpers, and optional Neponset support. Risks: much logic is timing-sensitive and stateful (`codec_nreset`, manual GPIO toggling, early SCR probing before paging), with bootloader assumptions called out in comments.

## `sources/bpf-next/arch/arm/mach-sa1100/clock.c`
- Purpose: initializes core SA11x0 clocks using common clk framework: fixed 32.768 kHz and 3.6864 MHz roots, computed MPLL, TUCR mux, and GPIO27 output clock for SA1111.
- Dependencies/integration: uses direct SA1100 register access (`GAFR`, `GPDR`, `TUCR`) and registers clkdev aliases for RTC, framebuffer, PCMCIA, SA1111, etc. Risks: enable/disable paths manipulate global pin mux under local IRQ disable, and rate calculation trusts `sa11x0_getspeed()`/`PPCR`.

## `sources/bpf-next/arch/arm/mach-sa1100/collie.c`
- Purpose: Sharp Collie board file: Scoop/LoCoMo devices, battery/charger GPIO lookups, UART modem-control callbacks through LoCoMo, flash partitions/VPP handling, LCD config, and `MACHINE_START`.
- Dependencies/integration: ties together SA11x0 generic helpers, Sharp Scoop/LoCoMo/UCB1x00 subsystems, and board-specific GPIO constants. Risks: UART `get_mctrl()` appears to AND `LOCOMO_GPIO_CTS & LOCOMO_GPIO_DSR` before read, which is suspicious; many subsystems are optional and registration warnings are mostly non-fatal.

## `sources/bpf-next/arch/arm/mach-sa1100/generic.c`
- Purpose: common SA11x0 machine support: CPU-frequency table, power-off/restart, platform-device registration for UDC/UART/MCP/SSP/FB/RTC/DMA, LCD/MTD/MCP/PCMCIA helper APIs, fixed-regulator registration, static IO maps, timer/IRQ init, memory-bus control, and wake helpers.
- Dependencies/integration: all SA1100 boards build on this file’s registration and low-level setup; depends on many SA1100 raw registers and common drivers. Risks: numerous helpers mutate global static platform devices in place, fixed-regulator registration allocates init data dynamically without visible lifetime management, and low-level GPIO/MBUS operations assume single-writer board code.

## `sources/bpf-next/arch/arm/mach-sa1100/generic.h`
- Purpose: declarations for shared SA1100 generic services such as mapping, IRQ/timer init, LCD/MTD/MCP/PCMCIA/fixed-regulator registration, PM late init, and CPU frequency helpers.
- Dependencies/integration: included by board files across this directory. Study note: exposes both board-facing helper APIs and low-level MBUS functions.

## `sources/bpf-next/arch/arm/mach-sa1100/h3600.c`
- Purpose: Compaq iPAQ H3600 board specialization over common H3xxx code, mainly LCD power sequencing and panel timing/format data.
- Dependencies/integration: uses H3xxx mapping/init plus SA11x0 LCD registration. Risks: LCD GPIO requests are cached after first success and then reused, so any later pin ownership conflict will be silent.

## `sources/bpf-next/arch/arm/mach-sa1100/h3xxx.c`
- Purpose: common support for iPAQ H3100/H3600 family: flash, UART PM/wake behavior, EGPIO expander, GPIO keys, micro-ASIC device, PCMCIA/UART GPIO lookup tables, IO mapping, and machine-wide initialization helpers.
- Dependencies/integration: board files like `h3600.c` call `h3xxx_map_io()`/`h3xxx_mach_init()`, while generic SA11x0 helpers register devices. Risks: UART PM path requests/frees GPIO on each state change, several global register defaults are hard-coded, and PCMCIA/UART lookup tables rely on exact device IDs.
