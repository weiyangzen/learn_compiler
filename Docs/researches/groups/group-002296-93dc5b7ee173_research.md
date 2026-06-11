## `sources/bpf-next/drivers/mfd/tps65010.c`
- Purpose: legacy MFD-style core for TPS6501x PMICs over SMBus byte ops, covering charger state tracking, GPIO/LED/vibrator control, low-power mode, debugfs inspection, IRQ deferral, and a singleton exported API for other drivers.
- Important symbols/config: `struct tps65010` caches IRQ-relevant register state (`chgstatus`, `regstatus`, `chgconf`, `nmask1/2`), owns `delayed_work`, `gpio_chip`, and model flags (`TPS65010..TPS65013`). Exported ABI is `tps65010_set_vbus_draw()`, `tps65010_set_gpio_out_value()`, `tps65010_set_led()`, `tps65010_set_vib()`, `tps65010_set_low_pwr()`, `tps65010_config_vregs1()`, `tps65010_config_vdcdc2()`, `tps65013_set_low_pwr()`.
- Dependencies: raw `i2c_smbus_*` register access, Linux workqueue/IRQ/debugfs/gpiochip APIs, and platform data via `struct tps65010_board` for board setup/teardown and allowed GPIO outputs.
- Integration role: probe sets IRQ masks, starts a synthetic first work pass, creates a debugfs file, optionally registers a 7-line gpiochip, and exposes a global `the_tps` used by external consumers instead of per-device handles.
- Risks: singleton design prevents multiple chips; many SMBus return values are not checked before being stored in `u8`; `tps65010_set_vbus_draw()` explicitly assumes non-SMP and uses IRQ disabling plus global state; IRQ/poll logic is partly heuristic and model-specific; GPIO helpers invert output semantics because the hardware uses “1 means drive low”.
- Study notes: focus on `tps65010_interrupt()` and `tps65010_work()` for charger/VBUS behavior, and on `probe()` for how old MFD drivers mixed policy, child registration, and exported helper APIs in one file.

## `sources/bpf-next/drivers/mfd/tps6507x.c`
- Purpose: minimal I2C MFD core for TPS6507x, mainly exposing bus read/write callbacks and registering fixed child devices.
- Important symbols/config: `tps6507x_devs[]` creates `"tps6507x-pmic"` and `"tps6507x-ts"` children; `tps6507x_i2c_read_device()` uses a two-message transfer; `tps6507x_i2c_write_device()` assembles a register-prefixed buffer capped by `TPS6507X_MAX_REGISTER`.
- Dependencies: plain I2C transfer APIs, OF match `"ti,tps6507x"`, MFD core, and the shared `struct tps6507x_dev` from `<linux/mfd/tps6507x.h>`.
- Integration role: probe allocates `tps6507x_dev`, stores bus ops into it, and hands child drivers a parent object that abstracts register access.
- Risks: no regmap, IRQ, revision probing, or per-child resources; buffer size check is only against `TPS6507X_MAX_REGISTER`, so correctness depends on header constants matching transaction expectations.
- Study notes: useful as a contrast with newer regmap-based MFD drivers; most device-specific behavior likely lives in the child drivers, not here.

## `sources/bpf-next/drivers/mfd/tps65086.c`
- Purpose: regmap-based MFD core for TPS65086, with IRQ domain setup and fixed regulator/GPIO/reset child devices.
- Important symbols/config: `tps65086_cells[]`, `tps65086_regmap_config`, volatile register table, `tps65086_irqs[]`, and `tps65086_irq_chip`. Probe reads `TPS65086_DEVICEID1/2` and logs part/OTP/revision.
- Dependencies: `devm_regmap_init_i2c()`, `regmap_add_irq_chip()`, `mfd_add_devices()`, DT compatible `"ti,tps65086"`.
- Integration role: establishes the parent `struct tps65086` with `regmap` and `irq_data`, then instantiates children using the regmap IRQ domain.
- Risks: child cleanup is partly manual (`mfd_add_devices()` plus explicit `regmap_del_irq_chip()`), unlike fully devm-managed patterns; no fallback path if `client->irq <= 0`, so children may exist without IRQ-backed fault signaling.
- Study notes: this is a straightforward “modern core” pattern: regmap config + irq_chip + child enumeration, with very little policy beyond variant identification.

## `sources/bpf-next/drivers/mfd/tps65090.c`
- Purpose: core regmap/IRQ/MFD driver for TPS65090, exposing PMIC and charger child devices and mapping two interrupt status registers into nested IRQs.
- Important symbols/config: `tps65090s[]` includes charger resources for `TPS65090_IRQ_VAC_STATUS_CHANGE`; `tps65090_irqs[]` maps INT1/INT2 bits; `tps65090_irq_chip` uses `.unmask_base`; `is_volatile_reg()` treats most registers as volatile except masks and a few control registers.
- Dependencies: platform data or DT (`"ti,tps65090"`), regmap, regmap-irq, MFD core.
- Integration role: probe requires either `pdata` or `of_node`, initializes regmap, conditionally installs IRQ support, and passes a regmap IRQ domain to child devices.
- Risks: `tps65090s` is mutable static data; when `client->irq` is absent it permanently zeroes charger resources in the shared array, which is awkward if multiple instances were ever relevant; no remove callback is defined for MFD children because this is init-only style.
- Study notes: pay attention to the difference between parent IRQ presence and child resource publication; this file intentionally suppresses child IRQ resources when the parent line is missing.

## `sources/bpf-next/drivers/mfd/tps65217.c`
- Purpose: TPS65217 MFD core with custom IRQ domain/chip handling, password-protected register writes, and child registration for PMIC, backlight, charger, and power button.
- Important symbols/config: `tps65217_irq_chip` uses bus lock/sync unlock to batch mask writes; `tps65217_reg_write()` implements `TPS65217_PROTECT_NONE/L1/L2`; `tps65217_set_bits()`/`clear_bits()` export masked updates; `tps65217_probe()` optionally honors `ti,pmic-shutdown-controller`.
- Dependencies: regmap I2C, manual `irq_domain_create_linear()`, threaded parent IRQ, MFD core, DT compatible `"ti,tps65217"`.
- Integration role: parent provides both register helpers and nested IRQ mapping for child drivers; if no hardware IRQ exists, child IRQ resources are stripped by mutating `tps65217s[]`.
- Risks: `tps65217_irq_init()` return value is ignored in probe when `client->irq` is present; static child array mutation is global; remove manually disposes IRQ mappings and domain, so probe/remove symmetry matters.
- Study notes: this file is useful for studying older custom nested-IRQ frameworks before regmap-irq became the default.

## `sources/bpf-next/drivers/mfd/tps65218.c`
- Purpose: TPS65218 parent driver with passworded register writes, regmap-irq setup, DT-driven voltage supervision configuration, and child creation for power button, GPIO, and regulators.
- Important symbols/config: `tps65218_reg_write()` supports `TPS65218_PROTECT_NONE/L1`; `tps65218_update_bits()` serializes writes with `tps_lock`; `tps65218_irqs[]` defines two INT banks; probe applies DT properties `ti,strict-supply-voltage-supervision`, `ti,under-voltage-hyst-microvolt`, and `ti,under-voltage-limit-microvolt`.
- Dependencies: regmap/regmap-irq I2C stack, MFD core, DT compatible `"ti,tps65218"`.
- Integration role: configures device policy from DT before exposing children, so child drivers see the already-programmed supervisor behavior.
- Risks: DT helper functions call `tps65218_update_bits()` but ignore its return value, then return success; `devm_regmap_add_irq_chip()` is called with `tps->irq` unconditionally, so behavior when no IRQ exists depends on regmap-irq semantics outside this file.
- Study notes: most interesting code is the DT-to-register translation in the three `tps65218_voltage_set_*()` helpers.

## `sources/bpf-next/drivers/mfd/tps65219.c`
- Purpose: multi-variant core for TPS65214/TPS65215/TPS65219, combining variant-specific MFD cell sets, detailed regmap-irq topologies, optional power-button child creation, and restart/power-off handlers.
- Important symbols/config: large variant-specific IRQ resource arrays; `chip_info_table[]` selects `irq_chip` and cell list from `i2c_get_match_data()`; reset/shutdown paths are `tps65219_warm_reset()`, `tps65219_cold_reset()`, `tps65219_soft_shutdown()`.
- Dependencies: I2C regmap, regmap-irq with sub-IRQ maps, MFD core, reboot/sys-off framework, DT compatibles `"ti,tps65214"`, `"ti,tps65215"`, `"ti,tps65219"`.
- Integration role: probe chooses the PMIC variant, optionally unlocks TPS65214 registers, registers variant-appropriate children, maybe adds a separate `"tps65219-pwrbutton"` child if `ti,power-button` is set, and installs restart/power-off callbacks.
- Risks: no explicit guard for absent `client->irq`; all IRQ plumbing assumes an IRQ line is usable; correctness depends heavily on header-defined interrupt IDs/masks matching each variant’s register map; resource lists are long and easy to desynchronize from child expectations.
- Study notes: this file is the main variant-dispatch hub; study `chip_info_table`, sub-IRQ offset maps, and per-variant `regmap_irq_chip` definitions together.

## `sources/bpf-next/drivers/mfd/tps6586x.c`
- Purpose: full-featured core for TPS6586x PMICs, exporting register helpers, custom nested IRQ handling, optional board-specific subdevice registration, and restart/power-off support.
- Important symbols/config: exported APIs `tps6586x_{read,write,reads,writes,set_bits,clr_bits,update,irq_get_virq,get_version}`; `tps6586x_irqs[]` maps logical IRQs to mask-register locations; `tps6586x_cell[]` adds gpio/regulator/rtc/onkey children; DT parser only fills minimal platform data (`pm_off`, bases).
- Dependencies: regmap I2C, manual IRQ domain, threaded parent IRQ, platform-device child creation, MFD core, sys-off handlers, OF compatible `"ti,tps6586x"`.
- Integration role: parent acts as both shared regmap service layer and IRQ demux for child/platform subdevices; it also supports extra board-supplied subdevices beyond the fixed MFD cells.
- Risks: manual subdevice registration/removal is more error-prone than `mfd_add_devices()` alone; `request_threaded_irq()`/`free_irq()` are manual; `pdata` is effectively required even with DT, since DT parser creates only a sparse structure; no explicit IRQ domain teardown is visible on remove.
- Study notes: this is a hybrid design mixing MFD cells and arbitrary platform subdevices, useful for understanding pre-devm MFD patterns.

## `sources/bpf-next/drivers/mfd/tps65910.c`
- Purpose: parent driver for TPS65910/TPS65911, with chip-specific regmap-irq selection, DT/platform-data parsing, clock/sleep configuration, optional global power-off hook, and child enumeration.
- Important symbols/config: separate `tps65910_irqs[]` and `tps65911_irqs[]`; `tps65910_irq_init()` picks `tps65910_irq_chip` vs `tps65911_irq_chip`; `tps65910_parse_dt()` reads thresholds and sleep/clock booleans; `tps65910_power_off()` writes `DEVCTRL_DEV_OFF_MASK`.
- Dependencies: regmap I2C, regmap-irq, MFD core, DT compatibles `"ti,tps65910"` / `"ti,tps65911"`, global `pm_power_off`.
- Integration role: probe performs a dummy I2C send for silicon erratum SWCZ010, configures IRQ/clock/sleep policy, optionally installs a system-wide poweroff callback, then registers gpio/pmic/rtc/power children.
- Risks: several helper return values are ignored (`tps65910_irq_init()`, `tps65910_ck32k_init()`, `tps65910_sleepinit()`); `pm_power_off` is legacy global state; volatile-reg logic depends on `dev_get_drvdata()` being ready during regmap use.
- Study notes: examine this file together with `tps65911-comparator.c`; the board data parsed here feeds that child’s threshold programming.

## `sources/bpf-next/drivers/mfd/tps65911-comparator.c`
- Purpose: simple platform child for TPS65911 comparator thresholds, programming two comparator registers and exposing read-only sysfs threshold attributes.
- Important symbols/config: `COMP_VSEL_TABLE[]` maps register indices to millivolts; `comp_threshold_set()` chooses the smallest supported threshold not below the requested voltage; `DEVICE_ATTR(comp1_threshold)` and `DEVICE_ATTR(comp2_threshold)` expose current programmed values.
- Dependencies: parent `struct tps65910` regmap, platform data `struct tps65910_board` for `vmbch_threshold` and `vmbch2_threshold`, platform driver name `"tps65911-comparator"`.
- Integration role: consumes thresholds parsed or provided by the parent board data and provides a lightweight userspace inspection surface.
- Risks: no writable sysfs interface; `comp_threshold_set()` assumes the voltage table is monotonic and can overshoot to `uV_max`; remove retrieves parent drvdata but does not use it.
- Study notes: despite the name, the file is narrowly about threshold programming and sysfs exposure, not IRQ handling.

## `sources/bpf-next/drivers/mfd/tps65912-core.c`
- Purpose: shared core for TPS65912x, exporting regmap configuration and a `tps65912_device_init()` helper used by both I2C and SPI transport drivers.
- Important symbols/config: `tps65912_cells[]` creates regulator and GPIO children; `tps65912_irqs[]` spans 4 interrupt status banks; `tps65912_regmap_config` is exported and marks `TPS65912_INT_STS..TPS65912_GPIO5` volatile.
- Dependencies: regmap-irq, MFD core, shared `struct tps65912` definition from the header.
- Integration role: transport-specific frontends only need to allocate `struct tps65912`, create a regmap, then call `tps65912_device_init()`.
- Risks: no variant probing or optional child logic here; correctness is delegated to header constants and transport setup.
- Study notes: this is a good example of transport/core split done cleanly with a reusable init helper.

## `sources/bpf-next/drivers/mfd/tps65912-i2c.c`
- Purpose: I2C transport frontend for TPS65912x, thin wrapper around the shared core.
- Important symbols/config: probe allocates `struct tps65912`, stores `client->irq`, creates an I2C regmap using exported `tps65912_regmap_config`, and calls `tps65912_device_init()`.
- Dependencies: I2C, regmap, shared core symbols, DT compatible `"ti,tps65912"`.
- Integration role: binds the generic core to I2C buses only; all policy lives in `tps65912-core.c`.
- Risks: very little local logic, so failures mainly come from regmap creation or shared-core init.
- Study notes: compare with the SPI sibling; the transport files are intentionally almost identical.

## `sources/bpf-next/drivers/mfd/tps65912-spi.c`
- Purpose: SPI transport frontend for TPS65912x, mirroring the I2C frontend.
- Important symbols/config: probe uses `devm_regmap_init_spi()` instead of I2C, stores `spi->irq`, and defers to `tps65912_device_init()`.
- Dependencies: SPI, regmap, shared core symbols, DT compatible `"ti,tps65912"`.
- Integration role: provides the same child/IRQ topology as the I2C driver but over SPI transport.
- Risks: same as I2C sibling; transport-specific CRC/framing is not handled here, so regmap SPI defaults must match hardware protocol.
- Study notes: the symmetry between I2C/SPI frontends makes the shared core the main place to study behavior.

## `sources/bpf-next/drivers/mfd/tps6594-core.c`
- Purpose: large shared core for LP8764, TPS65224, TPS652G1, TPS6593, and TPS6594, covering child-device topology, highly structured IRQ mapping, optional CRC enable sequencing across multi-PMIC setups, and power-off support.
- Important symbols/config: huge IRQ/resource tables for regulator/pinctrl/pfsm/esm/rtc/pwrbutton children; variant-specific `regmap_irq_chip`s; exported volatile tables `tps6594_volatile_table` and `tps65224_volatile_table`; CRC flow in `tps6594_enable_crc()`/`tps6594_set_crc_feature()`.
- Dependencies: regmap-irq, MFD core, OF, reboot/sys-off framework, completion API for CRC synchronization.
- Integration role: `tps6594_device_init()` is the central dispatcher: optionally enable CRC, force ACTIVE state, choose variant IRQ chip and child list, maybe add power-button/RTC children, and maybe register system-power-controller poweroff.
- Risks: shared static `regmap_irq_chip` structs are mutated per device (`irq_drv_data`, `name`), which is problematic if multiple instances probe concurrently; CRC synchronization assumes one primary notifies secondaries within a fixed timeout; variant selection changes child topology and interrupt register layout significantly.
- Study notes: separate the problem into three layers when reading: variant selection, IRQ description, and optional CRC feature enablement.

## `sources/bpf-next/drivers/mfd/tps6594-i2c.c`
- Purpose: I2C transport driver for the TPS6594-family core, including optional bus-level CRC framing and page-aware register access.
- Important symbols/config: module param `enable_crc`; custom regmap `.read`/`.write` handlers treat 16-bit reg addresses as `{reg,page}`; CRC helpers `tps6594_i2c_reg_read_with_crc()` and `_write_with_crc()` convert bulk access into per-register transactions when CRC is active.
- Dependencies: I2C transfer APIs, CRC8 helpers, regmap with custom bus ops, shared `tps6594_device_init()`, OF compatibles for five chip IDs.
- Integration role: resolves chip ID from OF match data, chooses the correct volatile table (`tps65224` variants differ), populates the CRC table, and hands control to the shared core.
- Risks: `tps6594_i2c_regmap_config` is a mutable static and probe rewrites its `volatile_table`, so multiple variant instances can race or leak configuration across probes; CRC mode disables auto-increment efficiency by forcing single-register loops.
- Study notes: the transport encoding is the main substance here: register low byte plus page-derived I2C target address.

## `sources/bpf-next/drivers/mfd/tps6594-spi.c`
- Purpose: SPI transport driver for the TPS6594 family, with optional CRC framing and page/read-bit encoding in the SPI header.
- Important symbols/config: module param `enable_crc`; `TPS6594_SPI_PAGE_SHIFT` and `TPS6594_SPI_READ_BIT`; custom regmap `reg_read`/`reg_write` functions build 2-byte SPI headers and append CRC when enabled.
- Dependencies: SPI, CRC8, custom regmap bus ops, shared `tps6594_device_init()`, same OF chip matrix as the I2C frontend.
- Integration role: transport-specific probe identifies chip variant, selects volatile table, initializes regmap, populates CRC table, and reuses the common core.
- Risks: same mutable-static-config issue as the I2C frontend (`tps6594_spi_regmap_config.volatile_table` is reassigned); SPI implementation forces single-read/single-write regmap behavior.
- Study notes: compare with the I2C frontend to see how the family’s CRC feature is transport-agnostic at the core layer but transport-specific on the wire.

## `sources/bpf-next/drivers/mfd/tqmx86.c`
- Purpose: platform MFD core for TQ-Systems TQMx86 PLD, discovered via DMI and exposing watchdog, GPIO, and optionally a soft OpenCores I2C controller.
- Important symbols/config: fixed IO port ranges, board-ID to name/clock-rate helpers, module params `gpio_irq` and `i2c1_irq`, mutable resource arrays for optional IRQs, and `ocores_i2c_platform_data` pre-populated with a 24c32 EEPROM at `0x50`.
- Dependencies: DMI for discovery, IO port mapping and direct inb/ioread/iowrite access, MFD core, platform devices, `ocores-i2c` platform data ABI.
- Integration role: DMI callback creates a `"tqmx86"` platform device; probe reads PLD identity, configures shared IRQ routing registers if requested, conditionally registers the soft I2C child, then always registers watchdog and GPIO children.
- Risks: hardware configuration is partly controlled by module parameters rather than firmware description; shared mutable resource structs are patched at runtime; IRQ setup verifies support only by register readback, not by end-to-end interrupt testing.
- Study notes: this is not regmap/I2C-based at all; it is a board PLD MFD implemented through legacy x86 IO space and DMI-driven instantiation.

## `sources/bpf-next/drivers/mfd/twl-core.c`
- Purpose: central core for TWL4030/TWL5030/TWL60x0/TPS659x0 families, managing multi-slave I2C topology, per-slave regmaps, exported register access helpers, clock init, IRQ bootstrap, and OF child population.
- Important symbols/config: `struct twl_private` and `twl_client`; `twl4030_map[]`/`twl6030_map[]` translate logical module numbers to slave ID + base address; exported helpers include `twl_i2c_read()`, `twl_i2c_write()`, `twl_set_regcache_bypass()`, `twl_rev()`, `twl_get_type()`, `twl_get_version()`, `twl_get_hfclk_rate()`.
- Dependencies: multiple I2C slave addresses via `i2c_new_dummy_device()`, per-slave regmaps, class-specific IRQ helpers from `twl-core.h`, OF population, clock framework, global `pm_power_off` for TWL6030.
- Integration role: one bound I2C device fans out into several logical subchips and OF-described children; this file is the shared service layer other TWL subdrivers call through the exported APIs.
- Risks: singleton `twl_priv` means only one chip instance is supported; many operations assume platform/OF wiring and specific class bits in `id->driver_data`; some helper calls ignore return values; global `pm_power_off` and global singleton state make teardown delicate.
- Study notes: understand this file in three passes: address mapping and regmap setup, exported access API, then class-specific init hooks like clocks and IRQs.

## `sources/bpf-next/drivers/mfd/twl-core.h`
- Purpose: tiny internal header declaring the TWL4030/TWL6030 IRQ init/exit hooks used by `twl-core.c` and IRQ support files.
- Important symbols/config: `twl6030_init_irq()`, `twl6030_exit_irq()`, `twl4030_init_irq()`, `twl4030_exit_irq()`, `twl4030_init_chip_irq()`.
- Dependencies: only the C files in this directory; no standalone logic.
- Integration role: ties the transport/core file to per-family IRQ implementations without exposing those helpers in public UAPI-style headers.
- Risks: none in isolation; correctness depends on matching definitions elsewhere.
- Study notes: this file mainly signals that TWL IRQ support is split by family and compiled as internal helpers.

## `sources/bpf-next/drivers/mfd/twl4030-audio.c`
- Purpose: MFD subdriver for the TWL4030 audio block, mediating shared audio resources and spawning codec/vibra children based on platform data or DT.
- Important symbols/config: global `twl4030_audio_dev`; resource reference counting via `struct twl4030_audio_resource`; exported APIs `twl4030_audio_enable_resource()`, `twl4030_audio_disable_resource()`, `twl4030_audio_get_mclk()`.
- Dependencies: parent TWL exported I2C helpers, platform data `struct twl4030_audio_data`, MFD core, OF child detection for `"codec"` or `ti,enable-vibra`.
- Integration role: programs APLL input-frequency bits from `twl_get_hfclk_rate()`, tracks resource users for codec power/APLL, and conditionally creates `"twl4030-codec"` and `"twl4030-vibra"` child devices.
- Risks: uses a global singleton `twl4030_audio_dev`, so multiple instances are not really supported; resource enable/disable assumes parent register accesses succeed and are serialized only by a local mutex.
- Study notes: the key idea is shared-resource reference counting around common codec power rails, not audio streaming logic.

## `sources/bpf-next/drivers/mfd/twl4030-irq.c`
- Purpose: custom nested IRQ implementation for TWL4030/TWL5031, modeling the PIH first-stage interrupt fan-in and multiple SIH second-stage interrupt blocks.
- Important symbols/config: `struct sih` describes each secondary interrupt handler bank; `sih_modules_twl4030[]` and `sih_modules_twl5031[]` encode family-specific banks; `twl4030_init_sih_modules()`, `twl4030_sih_setup()`, `handle_twl4030_pih()`, and `handle_twl4030_sih()` form the control flow.
- Dependencies: parent TWL register helpers, legacy IRQ descriptor APIs, manual IRQ descriptor allocation, threaded IRQ handlers, internal header `twl-core.h`.
- Integration role: `twl4030_init_irq()` creates a legacy IRQ domain for PIH plus PWR IRQs, initializes SIH mask/control registers, sets up nested IRQ handlers, and binds the chip-level IRQ line to the PIH threaded handler.
- Risks: cleanup is incomplete (`twl4030_exit_irq()` explicitly says it cannot yet clean up IRQs); design depends on sleeping I2C access in threaded context; lots of table-driven register offsets make header/file synchronization critical.
- Study notes: this file is the best example in the set of a hand-rolled hierarchical IRQ design predating generic regmap-irq usage.

## `sources/bpf-next/drivers/mfd/twl4030-power.c`
- Purpose: TWL4030 power-sequencing/configuration driver, handling PM master script loading, resource remap programming, and optional system power-off hookup.
- Important symbols/config: script-writing helpers (`twl4030_write_script_*`), sequence config helpers (`twl4030_config_*_sequence`), resource programming via `twl4030_configure_resource()`, and exported `twl4030_remove_script()`. DT match data bundles canned OMAP3 reset/idle scripts and resource configs.
- Dependencies: TWL parent I2C helpers, platform/DT `struct twl4030_power_data`, machine-specific checks (`machine_is_omap_3430sdp()`, `machine_is_omap_ldp()`), global `pm_power_off`.
- Integration role: unlocks PM master protected registers, loads/patches scripts into PM memory, configures resource groups/types/remap states, and if requested installs `twl4030_power_off()` as the system poweroff callback.
- Risks: heavy reliance on hard-coded PM script addresses and resource tables; uses global `pm_power_off`; some policy still depends on machine-specific quirks in this source; misordered scripts are warned about because they can cause boot failure.
- Study notes: read this as a PMIC microcode loader plus static policy translator from board data/DT into PM master scripts and resource remap registers.
