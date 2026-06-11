## `sources/bpf-next/drivers/mfd/wm8994-core.c`
- Purpose: I2C-backed MFD core for WM1811/WM8994/WM8958 audio codecs. It identifies the chip, acquires regulators, selects the right regmap/cache model, applies revision patches, initializes IRQs, and registers child devices for codec, GPIO, and on-chip LDOs.
- Important symbols: `wm8994_device_init()/wm8994_device_exit()` drive lifetime; `wm8994_suspend()/wm8994_resume()` implement runtime PM around regulator bulk enable/disable plus regcache mode changes; `wm8994_regulator_devs` and `wm8994_devs` describe MFD children; `wm8994_*_main_supplies[]` define per-variant power rails; `wm8994_*_patch[]` carry revision-specific register fixes.
- Dependencies/configuration: relies on `regmap`, `regulator_bulk_*`, `mfd_add_devices`, runtime PM, OF parsing, and helper APIs from `wm8994.h` plus public WM8994 register/type headers. DT properties parsed here include `wlf,gpio-cfg`, `wlf,micbias-cfg`, lineout mode flags, `wlf,spkmode-pu`, `wlf,csnaddr-pd`.
- Integration role: this is the hub that turns a raw I2C device into a multi-function device tree with power, IRQ, and register-cache state ready for subdrivers. `wm8994_i2c_probe()` only allocates state, creates a base regmap, and then defers to `wm8994_device_init()`.
- Risks: OF parsing appears suspicious: `wlf,ldoena-always-driven` is ORed into `pdata->lineout2fb` instead of `pdata->ldo_ena_always_driven`, while later suspend logic uses `ldo_ena_always_driven`; that property may be ignored. There are `BUG()` paths on unexpected device type. Reset writes reuse `wm8994_reg_read()` inline without explicit read-error handling. Child regulators are intentionally non-devres-managed because parent/child teardown ordering matters.
- Study notes: the init sequence is “bootstrap LDO child devices -> get/enable main supplies -> read ID/revision -> swap in variant regmap/cache -> hard reset -> apply patch -> GPIO/pull/LDO config -> IRQ init -> register functional children”. Suspend is cache-centric: sync selected wake-relevant registers, switch cache-only on, then drop supplies.

## `sources/bpf-next/drivers/mfd/wm8994-irq.c`
- Purpose: IRQ-domain and regmap-IRQ glue for WM8994-family chips, exposing codec/GPIO interrupt sources to child devices.
- Important symbols: `wm8994_irqs[]` maps logical IRQ indices to status/mask bits; `wm8994_irq_chip` describes the two-register interrupt controller; `wm8994_irq_init()/wm8994_irq_exit()` are exported entry points used by the core driver. The edge-trigger shim uses `wm8994_edge_irq()`, `wm8994_edge_irq_map()`, and `wm8994_edge_irq_ops`.
- Dependencies/configuration: depends on `regmap_add_irq_chip`, IRQ domains, GPIO APIs, and platform data fields `irq_flags` and `irq_gpio`. Default top-level flags are `IRQF_TRIGGER_HIGH | IRQF_ONESHOT`, but edge-triggered systems are special-cased through a synthetic one-IRQ domain.
- Integration role: `wm8994_irq_init()` decides whether the parent IRQ can be used directly or must be translated through a GPIO edge handler; after registration it unmasks the top-level interrupt controller with `WM8994_INTERRUPT_CONTROL = 0`.
- Risks: `WM8994_IRQ_GPIO(9)` uses `WM8994_GP8_EINT`, which looks like a likely table typo. In the edge-trigger path, `regmap_add_irq_chip()` is registered on the mapped synthetic IRQ, but `wm8994_irq_exit()` always calls `regmap_del_irq_chip(wm8994->irq, ...)`; cleanup may not match setup. The edge IRQ domain created by `irq_domain_create_linear()` is not torn down here. `wm8994_edge_irq()` spins while the GPIO reads asserted, so a stuck-high line could loop indefinitely.
- Study notes: there are two interrupt layers in the edge-trigger case: a GPIO-backed threaded parent handler repeatedly dispatches one nested virq, and the regmap IRQ core then fans that out to per-source nested interrupts for children.

## `sources/bpf-next/drivers/mfd/wm8994-regmap.c`
- Purpose: variant-specific register-cache metadata for WM1811, WM8994, and WM8958: reset defaults, readable register filters, volatile register filters, and exported `regmap_config` objects.
- Important symbols: `wm1811_defaults[]`, `wm8994_defaults[]`, `wm8958_defaults[]` are the cache baselines; `wm1811_readable_register()`, `wm8994_readable_register()`, `wm8958_readable_register()` gate legal register access; `wm*_volatile_register()` decide what must bypass cache; exported configs are `wm1811_regmap_config`, `wm8994_regmap_config`, `wm8958_regmap_config`, and the minimal `wm8994_base_regmap_config`.
- Dependencies/configuration: depends on WM8994 register-number macros from the public headers and on `struct wm8994` state via `dev_get_drvdata()` in `wm1811_volatile_register()`. All full configs use `REGCACHE_MAPLE`.
- Integration role: `wm8994-core.c` starts with `wm8994_base_regmap_config` just to talk over I2C, then reinitializes the cache with the correct exported config once chip ID/revision is known. That makes this file central to correct cache behavior and legal register coverage.
- Risks: the readable/volatile tables are large, hand-maintained switch statements and default arrays; omissions or wrong inclusions would silently corrupt cache sync semantics. `wm1811_volatile_register()` changes GPIO6 volatility based on `cust_id`/revision, so correct early population of driver state matters.
- Study notes: the hierarchy is incremental: WM8994 extends WM1811’s readable set, and WM8958 extends WM8994’s. The “base” config intentionally omits cache/readability rules because it is only used before variant detection.

## `sources/bpf-next/drivers/mfd/wm8994.h`
- Purpose: tiny internal header exporting the four regmap configuration objects shared between WM8994 MFD source files.
- Important symbols: externs for `wm1811_regmap_config`, `wm8994_regmap_config`, `wm8958_regmap_config`, and `wm8994_base_regmap_config`.
- Dependencies/configuration: only pulls in `<linux/regmap.h>`.
- Integration role: keeps the core probe path and regmap table implementation loosely split while sharing a stable internal interface.
- Risks: low; this file is purely declaration-level plumbing.
- Study notes: the split between `base` and per-variant configs is a key pattern in this driver family.

## `sources/bpf-next/drivers/mfd/wm8997-tables.c`
- Purpose: data-table file for WM8997/Arizona-class devices, containing silicon patch data, IRQ maps, readable/volatile filters, register defaults, and the final I2C regmap configuration.
- Important symbols: `wm8997_reva_patch[]` plus `wm8997_patch()` for rev-A workaround writes; exported IRQ chip descriptors `wm8997_aod` and `wm8997_irq`; `wm8997_reg_default[]`; `wm8997_readable_register()` and `wm8997_volatile_register()`; exported `wm8997_i2c_regmap`.
- Dependencies/configuration: depends on Arizona MFD core/register headers and `regmap`. The regmap is 32-bit addressed, 16-bit valued, with big-endian register/value formatting and `REGCACHE_MAPLE`.
- Integration role: this is declarative support code for a higher-level WM8997 core driver. It defines what registers exist, which ones are cacheable, which interrupts can be surfaced, and what boot-time patching must occur.
- Risks: the readable-register switch and default table are extremely large; maintenance mistakes can be hard to detect and may only appear as cache sync or access faults. `wm8997_patch()` only patches revision `0`; later rev-specific handling would need explicit extension.
- Study notes: there are two interrupt domains described here: normal IRQs (`wm8997_irq`, 5 status registers) and AOD IRQs (`wm8997_aod`, 1 register). This file is almost entirely policy/data rather than control flow.

## `sources/bpf-next/drivers/mfd/wm8998-tables.c`
- Purpose: equivalent Arizona-class data-table file for WM8998-family codecs, with rev-A patching, AOD/normal IRQ maps, readable/volatile register filters, default register cache contents, and I2C regmap config.
- Important symbols: `wm8998_rev_a_patch[]` and `wm8998_patch()`; `wm8998_aod` and `wm8998_irq`; `wm8998_reg_default[]`; `wm8998_readable_register()` and `wm8998_volatile_register()`; exported `wm8998_i2c_regmap`.
- Dependencies/configuration: same Arizona/regmap stack as WM8997. The regmap also uses 32-bit big-endian register addresses, 16-bit big-endian values, `WM8998_MAX_REGISTER = 0x31ff`, and `REGCACHE_MAPLE`.
- Integration role: supplies the chip-specific tables that let a generic Arizona core speak WM8998 correctly, especially around IRQ topology, register visibility, and cache restore behavior.
- Risks: `wm8998_patch()` unconditionally applies the rev-A patch sequence with no revision check visible here, unlike `wm8997_patch()`. Whether that is safe depends on the unseen caller contract. As with WM8997, correctness depends heavily on massive hand-maintained register lists.
- Study notes: compared with WM8997, this file exposes a broader IRQ surface and more signal-routing tables, reflecting the larger AIF/ASRC/SPDIF feature set. The AOD IRQ chip includes `wake_base` and `wake_invert`, which is a notable power-management distinction.

## `sources/bpf-next/drivers/mfd/wm97xx-core.c`
- Purpose: AC97-based MFD core for WM9705/WM9712/WM9713 codecs. It identifies the codec by AC97 vendor ID, creates an AC97 regmap with variant-specific defaults, and registers child devices for codec and touchscreen support.
- Important symbols: vendor ID constants `WM9705_VENDOR_ID`, `WM9712_VENDOR_ID`, `WM9713_VENDOR_ID`; per-variant `regmap_config`s and default tables; `wm97xx_readable_reg()`/`wm97xx_writeable_reg()` plus `wm9712_volatile_reg()`; `wm97xx_ac97_probe()/wm97xx_ac97_remove()`; MFD cell arrays `wm9705_cells`, `wm9712_cells`, `wm9713_cells`.
- Dependencies/configuration: depends on the AC97 codec framework, `snd_ac97_compat_alloc()/release()`, `devm_regmap_init_ac97()`, and MFD core registration. Platform data is sourced from `snd_ac97_codec_get_platdata()` and passed down to children as `struct wm97xx_platform_data`.
- Integration role: bridges the legacy AC97 transport into Linux MFD children. It is the only place in this subset that turns an `ac97_codec_device` into codec/touchscreen subdevices with a shared regmap and AC97 handle.
- Risks: the static `wm97xx_cells[]` arrays are mutated in probe to inject `platform_data` and `pdata_size`; that shared mutable state is risky if multiple devices probe concurrently. `struct wm97xx_priv` contains an unused `regmap` field in this visible code. Module description omits WM9705 even though it is supported.
- Study notes: the probe flow is “allocate private state -> allocate compat AC97 wrapper -> choose variant by vendor ID -> stamp shared child platform data -> create AC97 regmap -> add MFD children”. WM9712 gets a custom volatile override for `AC97_REC_GAIN`; the other variants reuse default AC97 volatility rules.

## `sources/bpf-next/drivers/misc/Kconfig`
- Purpose: Kconfig menu for “Misc devices”, defining a large set of independent driver options and including subordinate Kconfig files.
- Important symbols/configuration: for the provided ADI potentiometer drivers, `AD525X_DPOT` is the core tristate gated by `(I2C || SPI) && SYSFS`, while `AD525X_DPOT_I2C` and `AD525X_DPOT_SPI` separately enable the transport drivers and define module names `ad525x_dpot-i2c` and `ad525x_dpot-spi`. The file also declares many unrelated misc drivers and helper symbols such as `MISC_RTSX`.
- Dependencies/integration: this file is the configuration front-end paired with `drivers/misc/Makefile`; selecting symbols here controls which objects are linked there. The trailing `source` lines pull in additional subsystem-specific Kconfig fragments.
- Risks: configuration is intentionally decentralized, so understanding one driver often requires following both this file and a subordinate Kconfig/Makefile path. For AD525X specifically, transport options depend on the base symbol rather than selecting it automatically.
- Study notes: help text is useful for module naming and dependency semantics. For research on a misc driver, this file answers “how is it enabled?” before the Makefile answers “what gets built?”.

## `sources/bpf-next/drivers/misc/Makefile`
- Purpose: build wiring for `drivers/misc`, mapping Kconfig symbols to object files or subdirectories.
- Important symbols/configuration: the AD525X stack is split into `obj-$(CONFIG_AD525X_DPOT) += ad525x_dpot.o`, `obj-$(CONFIG_AD525X_DPOT_I2C) += ad525x_dpot-i2c.o`, and `obj-$(CONFIG_AD525X_DPOT_SPI) += ad525x_dpot-spi.o`. There are also unconditional subdir builds (`obj-y += eeprom/`, `cb710/`, `lis3lv02d/`, etc.) and composite-object rules such as `lan966x-pci-objs`.
- Dependencies/integration: directly consumes the symbols defined in `drivers/misc/Kconfig`. For modular builds this file determines final module composition and object naming.
- Risks: this file is easy to drift out of sync with Kconfig if symbol names change; the visible slice already mixes many styles (`obj-y`, `obj-$(CONFIG_...)`, composite `*-objs`). Research-wise, it only tells you build inclusion, not runtime dependencies.
- Study notes: for the AD525X drivers, the bus shims are separate compilation units layered on top of a common core object, which matches the source split in the provided transport files.

## `sources/bpf-next/drivers/misc/ad525x_dpot-i2c.c`
- Purpose: I2C/SMBus transport shim for the generic Analog Devices digital potentiometer core.
- Important symbols: the `write_*`/`read_*` helpers wrap SMBus byte/byte-data/word-data calls; `bops` packages them into `struct ad_dpot_bus_ops`; `ad_dpot_i2c_probe()` builds `struct ad_dpot_bus_data` and calls `ad_dpot_probe()` with the device ID’s `driver_data` and `name`; `ad_dpot_id[]` enumerates supported I2C parts.
- Dependencies/configuration: depends on the generic core interface in `ad525x_dpot.h`, Linux I2C SMBus helpers, and `CONFIG_AD525X_DPOT_I2C` build wiring from Kconfig/Makefile. Only legacy `i2c_device_id` matching is visible here.
- Integration role: this file contains no device-specific policy; it just adapts bus I/O so the shared core can handle sysfs/user-facing logic for multiple chips.
- Risks: probe requires `I2C_FUNC_SMBUS_WORD_DATA` unconditionally, which may reject adapters even for chips that only need simpler transactions. There is no visible OF/ACPI match table in this transport layer.
- Study notes: `id->driver_data` is the key variant selector passed to the common core. The bus-ops abstraction is the main architectural hook: I2C and SPI drivers differ almost entirely in how they fill `bops`.

## `sources/bpf-next/drivers/misc/ad525x_dpot-spi.c`
- Purpose: SPI transport shim for the same generic ADI digital potentiometer core.
- Important symbols: `write8()/write16()/write24()` and `read8()/read16()/read24()` implement protocol framing on top of `spi_write()`/`spi_read()`; `bops` binds those routines to the shared bus-ops interface; `ad_dpot_spi_probe()` forwards `spi_get_device_id(spi)->driver_data` and `name` into `ad_dpot_probe()`; `ad_dpot_spi_id[]` lists supported SPI parts.
- Dependencies/configuration: depends on SPI core and `ad525x_dpot.h`, and is built under `CONFIG_AD525X_DPOT_SPI`. Like the I2C file, only classic ID-table matching is visible here.
- Integration role: transport-only layer beneath the common digital-potentiometer core; it lets the same generic code serve a different wire protocol.
- Risks: `read16()` and `read24()` ignore the return value of the preceding `write16()/write24()` command phase, so a failed register-select write can be masked by a later read result. The implementation splits command and read into separate SPI calls rather than a single transfer sequence, which may be problematic for parts that require chip-select continuity across command/data phases.
- Study notes: the SPI path encodes “register + payload” widths explicitly in helper naming (`8/16/24`), which makes it easy to map chip command sizes but also pushes protocol assumptions into small wrappers rather than the generic core.
