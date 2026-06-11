## `sources/bpf-next/drivers/mfd/acer-ec-a500.c`
- Purpose: I2C MFD core for the Acer Iconia A500 embedded controller; exposes battery and LED child devices and optionally acts as system power controller.
- Important symbols: custom `regmap_bus` using `a500_ec_read()`/`a500_ec_write()`, register IDs like `REG_SHUTDOWN`/`REG_*_REBOOT`, global `a500_ec_client_pm_off`, restart notifier `a500_ec_restart_handler`.
- Dependencies/config: I2C SMBus word transfers, `regmap`, `mfd`, DT match `acer,a500-iconia-ec`, and `of_device_is_system_power_controller()` to opt into poweroff/restart hooks.
- Integration role: probe initializes regmap, adds `acer-a500-iconia-battery` and `acer-a500-iconia-leds`, then wires `pm_power_off` and restart handler if the DT node is marked as system power controller.
- Risks: poweroff/reboot paths ignore SMBus return values; global `a500_ec_client_pm_off` assumes a single active power-controller instance; `a500_ec_read()` sleeps after `REG_CURRENT_NOW`, which is device-specific timing hidden inside the transport layer.
- Study notes: firmware expects command opcode/register pairings, so the regmap abstraction is not generic register I/O; remove path carefully unregisters only if it owns `pm_power_off`.

## `sources/bpf-next/drivers/mfd/act8945a.c`
- Purpose: minimal MFD wrapper for the Active-semi ACT8945A PMIC over I2C.
- Important symbols: `act8945a_devs[]` creates `act8945a-regulator` and `act8945a-charger`; `act8945a_regmap_config` is plain 8-bit/8-bit.
- Dependencies/config: `devm_regmap_init_i2c()`, `devm_mfd_add_devices()`, I2C ID table and OF compatible `active-semi,act8945a`.
- Integration role: stores the regmap in I2C client data so child drivers can retrieve shared state; registers early via `subsys_initcall`.
- Risks: no IRQ, no chip ID validation, and no variant handling in this layer; child-driver correctness depends on DT matching the actual PMIC.
- Study notes: this is a classic “bus glue + cell registration” MFD with almost no policy in the core.

## `sources/bpf-next/drivers/mfd/adp5520.c`
- Purpose: base driver for ADP5520/ADP5501 PMIC-style MFD devices handling register access, IRQ fanout, suspend/resume, and manual child platform-device creation.
- Important symbols: `struct adp5520_chip`, exported helpers `adp5520_{read,write,set_bits,clr_bits}`, notifier APIs, threaded IRQ `adp5520_irq_thread()`, platform children `"adp5520-{keys,gpio,led,backlight}"`.
- Dependencies/config: SMBus byte data support, platform data `struct adp5520_platform_data`, interrupt support via `blocking_notifier_head`, PM ops using `DEFINE_SIMPLE_DEV_PM_OPS`.
- Integration role: probe validates SMBus capability and required platform data, initializes IRQ handling, exits standby, then conditionally instantiates children from platform data.
- Risks: no OF parsing path, so this driver depends on legacy platform data; child creation is manual and not `devm_` managed; suspend/resume ignore register I/O errors.
- Study notes: unlike newer MFD cores this exports direct register helpers to subdrivers instead of relying on regmap; IRQ delivery is logical-event based through notifier chains, not regmap-irq.

## `sources/bpf-next/drivers/mfd/adp5585.c`
- Purpose: full MFD core for ADP5585/ADP5589 keypad/GPIO/PWM chips, including variant-specific regmap defaults, firmware-property parsing, event/reset configuration, and IRQ dispatch.
- Important symbols: variant tables `adp5585_regmap_defaults[]`, `adp5585_fill_variant_config()`, event validators, firmware parsers for `adi,*` properties, `adp5585_setup()`, `adp5585_add_devices()`, threaded IRQ `adp5585_irq()`.
- Dependencies/config: heavy `regmap` use with raw defaults and MAPLE cache, optional `vdd` regulator and reset GPIO, OF compatibles for multiple suffix variants, PM cache sync on suspend/resume.
- Integration role: probe derives variant from match data, powers/resets the chip, verifies manufacturer ID, parses unlock/reset/keypad properties, programs shared hardware state, adds child GPIO/PWM/keypad devices based on firmware properties, then enables interrupts.
- Risks: variant value `0` is treated as invalid, so enum layout must keep “real variants” nonzero; many behaviors depend on DT properties and pin-usage bookkeeping, making misconfiguration easy; undocumented reset timings are hardcoded.
- Study notes: this file owns shared pin arbitration across children via `pin_usage`; it also exposes an internal notifier for FIFO events, so child input logic likely subscribes rather than polling registers directly.

## `sources/bpf-next/drivers/mfd/altera-a10sr.c`
- Purpose: SPI MFD core for the Arria10 system resource chip.
- Important symbols: readable/writeable/volatile register predicates for the MAX5 resource block, `altr_a10sr_regmap_config`, child cells `altr_a10sr_gpio` and `altr_a10sr_reset`.
- Dependencies/config: SPI mode 3, single-byte regmap with explicit read/write flag masks, OF compatible `altr,a10sr`.
- Integration role: probe configures SPI bus parameters, creates SPI regmap, then registers GPIO and reset subdevices.
- Risks: `spi_setup(spi)` return value is ignored; no device-ID validation; no IRQ or caching support.
- Study notes: regmap access policy is the main value here, encoding the chip’s sparse readable/writeable register set.

## `sources/bpf-next/drivers/mfd/altera-sysmgr.c`
- Purpose: platform sysmgr/syscon-style driver exposing an Altera/Intel SoCFPGA System Manager regmap, including a special secure-monitor-backed mode for Stratix 10.
- Important symbols: `struct altr_sysmgr`, exported `altr_sysmgr_regmap_lookup_by_phandle()`, SMC-backed `s10_protected_reg_{read,write}()`, shared `altr_sysmgr_regmap_cfg`.
- Dependencies/config: platform MMIO resources, `arm_smccc_smc()` for `altr,sys-mgr-s10`, device lookup by OF node, core init via `core_initcall`.
- Integration role: probe builds a regmap either over MMIO or secure monitor calls, stores it in driver data, and later other drivers can retrieve it by phandle through the exported helper.
- Risks: helper returns `-EPROBE_DEFER` when device is not yet bound, so consumers must handle deferred probing; `pr_err("regmap init failed")` lacks device context; no child devices are created here.
- Study notes: this is infrastructure, not a classic MFD cell container; its main ABI is the exported regmap lookup function.

## `sources/bpf-next/drivers/mfd/arizona-core.c`
- Purpose: large shared core for Wolfson/Cirrus Arizona codecs/PMIC-style devices, covering power sequencing, reset, runtime PM, patches, clocks, IRQ setup, and child MFD registration.
- Important symbols: `arizona_clk32k_enable/disable()`, boot/poll helpers, freerun SYSCLK patch helpers, runtime/system PM ops `arizona_pm_ops`, subdevice arrays per chip family, top-level `arizona_dev_init()` and `arizona_dev_exit()`.
- Dependencies/config: regmap, regulators, optional reset GPIO, runtime PM, external patch/IRQ/regmap configs declared elsewhere, DT parsing of old Wolfson bindings, multiple chip IDs/revisions.
- Integration role: bus-specific frontends populate `struct arizona` then call `arizona_dev_init()`, which powers the chip, validates ID, applies patches, configures clocks/micbias/GPIO defaults, initializes IRQs, and registers family-specific children like codec/gpio/haptics/pwm/ldo1/micsupp.
- Risks: complex multi-path power sequencing with many partial-failure unwinds; behavior depends strongly on `arizona->type`, revision, and whether DCVDD is external; several setup writes ignore return values late in init (for GPIO defaults/micbias).
- Study notes: this file is the center of the Arizona stack; understanding it requires tracking the lifetime of `regcache_cache_only`, `has_fully_powered_off`, and patch application across suspend/resume.

## `sources/bpf-next/drivers/mfd/arizona-i2c.c`
- Purpose: I2C transport frontend for Arizona devices.
- Important symbols: `arizona_i2c_probe()`, type-to-regmap-config switch, OF/I2C ID tables, `arizona_dev_init()`/`arizona_dev_exit()` delegation.
- Dependencies/config: match data must map to a supported family and matching `*_i2c_regmap`; PM hooks reuse `arizona_pm_ops`.
- Integration role: allocates `struct arizona`, creates the I2C regmap, fills `type/dev/irq`, and hands off all real initialization to the shared core.
- Risks: only some device families are supported on I2C here; unsupported type or missing config becomes probe failure immediately.
- Study notes: this file intentionally contains almost no policy beyond transport/regmap selection.

## `sources/bpf-next/drivers/mfd/arizona-irq.c`
- Purpose: shared interrupt infrastructure for Arizona devices, layering a primary IRQ thread over one or two regmap-irq domains.
- Important symbols: `arizona_request_irq()/free_irq()/set_irq_wake()`, primary thread `arizona_irq_thread()`, domain map helpers, `arizona_irq_init()`/`arizona_irq_exit()`, `ARIZONA_AOD_IRQ_INDEX` and `ARIZONA_MAIN_IRQ_INDEX`.
- Dependencies/config: chip-specific `regmap_irq_chip` descriptors from `arizona.h`, runtime PM during IRQ handling, optional legacy GPIO polling path under `CONFIG_GPIOLIB_LEGACY`.
- Integration role: selects proper IRQ tables by chip type/revision, creates a small virtual IRQ domain, attaches regmap IRQ chips for AOD and main interrupts, requests the physical IRQ, and exposes stable helper APIs to subdrivers/core.
- Risks: teardown unconditionally tries to delete both AOD and main mappings/chips; correctness depends on regmap IRQ descriptors matching silicon revision; IRQ polarity defaults are derived from parent controller and can be corrected only partially.
- Study notes: the two-level design matters: the physical IRQ only wakes the core thread, and child handlers use mapped nested IRQs from regmap-irq.

## `sources/bpf-next/drivers/mfd/arizona-spi.c`
- Purpose: SPI transport frontend for Arizona devices, with substantial ACPI board-quirk support.
- Important symbols: ACPI GPIO mappings/lookups, `arizona_spi_acpi_{windows,android,probe}()`, AOSP headset-button ranges, main `arizona_spi_probe()`.
- Dependencies/config: SPI regmap configs per type, optional ACPI companion handling, OF and ACPI match tables, reuse of `arizona_pm_ops`.
- Integration role: selects SPI regmap by matched family, optionally patches platform data from ACPI/board quirks, then delegates all hardware bring-up to `arizona_dev_init()`.
- Risks: ACPI paths encode platform assumptions such as forced `IRQF_TRIGGER_LOW`, fixed debounce, and headset mappings; wrong firmware tables can still require driver-side correction.
- Study notes: unlike the I2C frontend, this file owns meaningful policy for x86 tablet ACPI environments.

## `sources/bpf-next/drivers/mfd/arizona.h`
- Purpose: internal header tying Arizona transport/core/IRQ files together.
- Important symbols: extern declarations for per-bus regmap configs, regmap-irq chips, `arizona_pm_ops`, and exported lifecycle helpers `arizona_dev_init/exit()` and IRQ init/exit.
- Dependencies/config: includes `linux/mfd/arizona/core.h` transitively through users; relies on `struct arizona` definition from external headers.
- Integration role: defines the internal ABI across Arizona MFD compilation units.
- Risks: no local type definitions beyond externs, so mismatches between declarations and implementations would surface only at build/link time.
- Study notes: useful as an index of which chip families currently have dedicated regmap/IRQ descriptors.

## `sources/bpf-next/drivers/mfd/as3711.c`
- Purpose: I2C MFD core for the AMS AS3711 PMIC, exposing regulator and backlight children.
- Important symbols: static mutable `as3711_subdevs[]`, readable/volatile/precious reg predicates, `as3711_regmap_config`, ASIC ID readout in probe.
- Dependencies/config: OF compatible `ams,as3711`, optional platform data for regulator/backlight subdrivers, MAPLE regcache.
- Integration role: creates regmap, validates chip ID bytes, patches child `platform_data` pointers into the static cell array, then registers regulator and backlight children.
- Risks: mutable static `as3711_subdevs[]` is shared globally; the comment assumes probes cannot run simultaneously, which is fragile as a design premise; IRQ exists on the client but is explicitly unsupported.
- Study notes: the regmap marks interrupt status registers as precious, preventing accidental cache/read side effects.

## `sources/bpf-next/drivers/mfd/as3722.c`
- Purpose: core I2C MFD for AS3722 PMICs with regmap-irq integration and multiple child functions.
- Important symbols: `as3722_devs[]`, large `as3722_irqs[]`, `as3722_irq_chip`, access tables for readable/writable/cacheable ranges, `as3722_check_device_id()`, `as3722_configure_pullups()`.
- Dependencies/config: DT-only probe path, irq trigger type derived from parent IRQ, regmap-irq domain passed to children, system sleep PM ops.
- Integration role: probe parses DT pull-up/power-on options, initializes regmap, validates ASIC ID, installs regmap-irq, configures I/O voltage and AC_OK power-on behavior, adds pinctrl/regulator/rtc/adc/power-off/wdt children, and enables device wakeup.
- Risks: non-DT use is rejected; suspend/resume directly disable/enable the top IRQ regardless of child activity; property handling is probe-time only with no later reconciliation.
- Study notes: this file is a clean example of modern PMIC-core structure: access tables + regmap-irq + child resources via IRQ names.

## `sources/bpf-next/drivers/mfd/at91-usart.c`
- Purpose: tiny MFD selector that instantiates either SPI or serial child driver for an AT91 USART block depending on firmware property.
- Important symbols: `at91_usart_mode_probe()`, `at91_usart_spi_subdev`, `at91_usart_serial_subdev`, property `atmel,usart-mode`.
- Dependencies/config: platform device with DT compatible for AT91 USART; mode constants from `dt-bindings/mfd/at91-usart.h`.
- Integration role: reads the mode property, chooses one child cell, and registers it with `devm_mfd_add_devices()`.
- Risks: defaults silently to serial mode if property is missing; no validation beyond enum range.
- Study notes: this is a mode-demux wrapper, not a hardware-management core.

## `sources/bpf-next/drivers/mfd/atc260x-core.c`
- Purpose: shared ATC260x PMIC core for matching variants, customizing regmap locking, setting up IRQ chips, initializing hardware, and registering common child devices.
- Important symbols: custom `regmap_lock_mutex()/unlock`, variant selectors in `atc260x_match_device()`, initialization helpers `atc260x_cmu_reset()` and `atc260x_dev_init()`, exported `atc260x_device_probe()`.
- Dependencies/config: OF match data drives variant selection; per-variant regmap configs, regmap-irq chips, child-cell arrays, and init register descriptions are all defined here.
- Integration role: bus frontends call `atc260x_match_device()` to get a configured regmap template and device metadata, then call `atc260x_device_probe()` after regmap creation to initialize the chip, read revision, install regmap-irq, and add regulator/pwrc/onkey children.
- Risks: custom lock path uses `mutex_trylock()` during late atomic shutdown scenarios, which can fail silently from the caller’s perspective if regmap assumes strict locking; probe hard-requires an IRQ line.
- Study notes: the custom regmap lock is the unusual part; it exists specifically to improve poweroff-time access on slow buses.

## `sources/bpf-next/drivers/mfd/atc260x-i2c.c`
- Purpose: I2C bus frontend for ATC260x PMICs.
- Important symbols: `atc260x_i2c_probe()`, local `regmap_config` filled by `atc260x_match_device()`, OF matches for `actions,atc2603c` and `actions,atc2609a`.
- Dependencies/config: depends entirely on shared core helpers for variant detection and device probe.
- Integration role: allocates device struct, records IRQ, gets variant-specific regmap configuration, initializes I2C regmap, then delegates to `atc260x_device_probe()`.
- Risks: no non-DT match support; if core match fails nothing else happens.
- Study notes: thin glue file by design.

## `sources/bpf-next/drivers/mfd/atmel-flexcom.c`
- Purpose: platform MFD for Atmel Flexcom blocks that multiplex one physical block into USART/SPI/TWI mode.
- Important symbols: `struct atmel_flexcom`, mode register constants/macros, `atmel_flexcom_probe()`, resume hook `atmel_flexcom_resume_noirq()`.
- Dependencies/config: DT property `atmel,flexcom-mode`, I/O memory, one clock, child population through `devm_of_platform_populate()`.
- Integration role: probe reads desired mode, enables the clock briefly, programs `FLEX_MR`, disables the clock, then populates subdevices from child DT nodes; resume replays the mode register before children resume.
- Risks: only validates a narrow mode range; driver assumes programming the mode once is sufficient until suspend/resume.
- Study notes: key hardware rule is that only the selected serial function becomes clocked and register-accessible.

## `sources/bpf-next/drivers/mfd/atmel-hlcdc.c`
- Purpose: MFD core for Atmel/Microchip HLCDC/XLCDC blocks, exporting shared regmap/clock/IRQ state to PWM and display-controller children.
- Important symbols: custom regmap backend `regmap_atmel_hlcdc_reg_{read,write}()`, `struct atmel_hlcdc_regmap`, child cells `atmel-hlcdc-pwm` and `atmel-hlcdc-dc`.
- Dependencies/config: MMIO resource, primary IRQ, peripheral/slow clock and either `sys_clk` or `lvds_pll_clk`, platform OF match table.
- Integration role: probe maps registers, acquires clocks/IRQ, builds a custom regmap that waits for clock-domain sync on writes to key controller registers, stores `struct atmel_hlcdc`, then registers PWM and display-controller children.
- Risks: sync wait is only applied for low register offsets `<= ATMEL_HLCDC_DIS`; correctness depends on that boundary matching hardware semantics; no PM hooks in this core.
- Study notes: the custom regmap write path is the main architectural point, hiding HW synchronization constraints from child drivers.

## `sources/bpf-next/drivers/mfd/atmel-smc.c`
- Purpose: helper library for configuring Atmel/Microchip SMC/HSMC chip-select timing registers via regmap.
- Important symbols: exported `atmel_smc_cs_conf_*` setters/getters/apply helpers, internal `atmel_smc_cs_encode_ncycles()`, `atmel_hsmc_get_reg_layout()`, layout structs for `sama5d3` and `sama5d2`.
- Dependencies/config: `regmap`, timing/layout macros from `linux/mfd/syscon/atmel-smc.h`, OF compatible lookup for layout selection.
- Integration role: not a probe driver; provides reusable encoding logic and read/apply helpers for other drivers managing SMC timing registers.
- Risks: setter APIs return `-ERANGE` while still clamping to maximum encodable values, so callers must check return codes if exact timing matters.
- Study notes: the value here is the timing-field encoding logic, which abstracts datasheet-specific split MSB/LSB encodings.

## `sources/bpf-next/drivers/mfd/axp20x-i2c.c`
- Purpose: I2C transport frontend for the X-Powers AXP20x family.
- Important symbols: `axp20x_i2c_probe()`, OF and ACPI match tables, delegation to `axp20x_match_device()` and `axp20x_device_probe()`.
- Dependencies/config: match data must identify a supported PMIC variant; regmap is created from the core-selected config.
- Integration role: allocates `struct axp20x_dev`, fills transport fields, selects variant metadata via shared core, initializes I2C regmap, and hands off to the common core; remove delegates to `axp20x_device_remove()`.
- Risks: thin wrapper, so all policy and most failure modes come from the shared core.
- Study notes: ACPI support is only for `INT33F4`/AXP288 on this transport.

## `sources/bpf-next/drivers/mfd/axp20x-rsb.c`
- Purpose: sunXi RSB transport frontend for AXP20x-family PMICs.
- Important symbols: `axp20x_rsb_probe()`, OF match table for RSB-capable variants, `devm_regmap_init_sunxi_rsb()`.
- Dependencies/config: requires `sunxi-rsb` bus support and shared `axp20x` core helpers.
- Integration role: mirrors the I2C frontend but binds to `struct sunxi_rsb_device`; initializes regmap over RSB then invokes common probe/remove helpers.
- Risks: only a subset of PMICs are exposed here; any bus-specific quirks must be handled in the RSB regmap backend, not this file.
- Study notes: this file confirms the AXP core is transport-agnostic once `regmap` and match data exist.

## `sources/bpf-next/drivers/mfd/axp20x.c`
- Purpose: main MFD core for the large AXP15x/20x/22x/28x/31x/71x/80x/15060 family, defining regmaps, IRQ maps, child-cell topologies, poweroff handling, and variant selection.
- Important symbols: per-variant regmap access tables/configs, large `regmap_irq`/`regmap_irq_chip` tables, many child-cell arrays, `axp20x_match_device()`, `axp20x_device_probe()`, `axp20x_power_off()`.
- Dependencies/config: variant comes from bus/frontend match data; uses `regmap`, `regmap-irq`, MFD, OF properties for AXP806 mode and special no-IRQ behaviors, reboot/poweroff framework.
- Integration role: selects model-specific regmap/IRQ/cell layout, optionally falls back to regulator-only children when no IRQ is wired, programs AXP806 address-extension mode, installs regmap-irq, adds child devices, and registers a power-off handler for most variants.
- Risks: this file encodes a large amount of silicon-specific behavior and several special cases; mismatched variant data would misconfigure both regmap accessibility and IRQ decoding; no-IRQ fallback silently drops functionality.
- Study notes: the structure is highly table-driven; understanding a variant means tracing `match_device()` to its regmap config, IRQ chip, and cell list.

## `sources/bpf-next/drivers/mfd/bcm2835-pm.c`
- Purpose: MFD wrapper around the Broadcom BCM2835-family PM block, primarily exposing watchdog and optionally power-domain functionality.
- Important symbols: `bcm2835_pm_get_pdata()`, child cell arrays `bcm2835_pm_devs` and `bcm2835_power_devs`, SoC match data enum usage.
- Dependencies/config: platform resources with either named `reg-names` or old positional layout; optional ASB and RPiVid ASB mappings influence whether power child is registered.
- Integration role: probe maps PM and optional ASB regions, stores SoC type, always adds the watchdog child, and adds the power child if hardware/resources indicate full PM register visibility.
- Risks: compatibility with old DTBs relies on positional resource ordering; partial ASB mapping failures are silently downgraded to “no power child”.
- Study notes: this is a resource-discovery shim more than a functional PM core.

## `sources/bpf-next/drivers/mfd/bcm590xx.c`
- Purpose: I2C MFD core for Broadcom BCM59054/BCM59056 PMUs with separate primary and secondary I2C address spaces.
- Important symbols: primary/secondary regmap configs, `bcm590xx_parse_version()`, child cell `bcm590xx-vregs`, PMU ID/revision register constants.
- Dependencies/config: OF match data supplies expected PMU ID; secondary I2C client is created at primary address with bit 2 set.
- Integration role: probe creates regmaps for both address spaces, validates PMU ID against compatible, reads analog/digital revision fields, then registers voltage-regulator children.
- Risks: manual `i2c_new_dummy_device()` lifecycle requires explicit unregister on failure; no IRQ or additional child functions visible here.
- Study notes: the interesting design point is the dual-address PMU model represented as two shared regmaps inside one core object.

## `sources/bpf-next/drivers/mfd/bd9571mwv.c`
- Purpose: common I2C MFD core for ROHM BD9571MWV-M and BD9574MWF-M PMICs with per-product regmap and IRQ policy.
- Important symbols: separate readable/writable/volatile tables and `regmap_config`s for each product, shared `bd9571mwv_irqs[]`, `bd957x_identify()`, `bd9571mwv_probe()`.
- Dependencies/config: initial product detection uses raw SMBus read of `PRODUCT_CODE`; afterward probe selects regmap config, IRQ chip, and child cells (`*-regulator`, `*-gpio`).
- Integration role: identifies which PMIC variant is present, initializes matching regmap, validates vendor/product/revision registers, installs regmap-irq, then registers children in the IRQ domain.
- Risks: probe assumes `client->irq` is usable and passes it directly to `devm_regmap_add_irq_chip()`; first product-code read bypasses regmap and can fail before any richer diagnostics.
- Study notes: product-specific access tables differ noticeably, so subdriver expectations must match the chosen core variant.

## `sources/bpf-next/drivers/mfd/bq257xx.c`
- Purpose: simple MFD core for the TI BQ25703A charger/buck-boost device.
- Important symbols: `bq25703_regmap_config` with 8-bit regs / 16-bit little-endian values, writeable/volatile access tables, child cells `bq257xx-regulator` and `bq257xx-charger`.
- Dependencies/config: I2C transport, OF compatible `ti,bq25703a`, shared device container `struct bq257xx_device`.
- Integration role: probe allocates device state, creates regmap, stores clientdata, and registers charger and regulator children.
- Risks: no chip-ID validation, no IRQ support, and no variant abstraction yet despite generic `bq257xx` naming.
- Study notes: this is a narrowly scoped core that mainly contributes a correct register-format description for children.

## `sources/bpf-next/drivers/mfd/cgbc-core.c`
- Purpose: core driver for the Congatec Board Controller, exposing watchdog/GPIO/I2C/hwmon/backlight children through an I/O-port command/session protocol.
- Important symbols: session/command register layout macros, `cgbc_session_request()/release()`, exported `cgbc_command()`, child cell list `cgbc_devs[]`, DMI-based module init.
- Dependencies/config: x86 DMI detection for specific boards, I/O port resources, synchronous polling with `readx_poll_timeout`, mutex serialization, sysfs attribute `cgbc_version`.
- Integration role: module init checks DMI and synthesizes a platform device with fixed I/O resources; probe maps ports, opens a controller session, queries firmware version, then registers MFD children. `cgbc_command()` is the shared transport API for children.
- Risks: platform device is created before driver registration in init and removed separately on exit; command protocol is timing-sensitive and uses ad hoc checksum/mode switching; only DMI-listed boards are supported.
- Study notes: unlike regmap-based MFDs, this core exports a packet protocol function and keeps the session open for the device lifetime.

## `sources/bpf-next/drivers/mfd/cros_ec_dev.c`
- Purpose: ChromeOS EC platform driver that discovers EC capabilities and hotplugs a variable set of child devices plus a userspace-visible class device.
- Important symbols: `struct class cros_class`, feature-to-name and feature-to-cells tables, `ec_device_probe()`, hotplugged child arrays for sensor hub, GPIO, RTC, UCSI, charger, LEDs, PCHG, platform tools, VBC, etc.
- Dependencies/config: parent provides `struct cros_ec_platform` and underlying EC transport/protocol state; uses EC feature commands, optional DMI quirk for Lightbar, OF property `google,has-vbc-nvram`.
- Integration role: allocates `struct cros_ec_dev`, creates `/sys/class/chromeos/<ec_name>` device, probes EC features and other commands, and dynamically adds only the subdevices supported by the firmware/platform.
- Risks: many child-add failures are logged but not fatal, so platform functionality can degrade partially; feature detection is command-based and therefore probe-time dependent on EC responsiveness.
- Study notes: this is more dynamic than typical MFDs: children are runtime capability-driven rather than fixed by compatible string alone.
