## `sources/bpf-next/drivers/leds/leds-lp5569.c`
- Purpose: chip-specific driver glue for TI LP5569, built on the shared `lp55xx` core. It defines LP5569 register map, engine memory layout, self-test flow, sysfs attributes, and the `i2c_driver`.
- Important symbols/config: `LP5569_*` register/bit macros, `LP5569_PAGES_PER_ENGINE=4`, `LP5569_MAX_LEDS=9`, `LP5569_DEFAULT_CONFIG`, `lp5569_cfg` (`struct lp55xx_device_config`), `lp5569_group` sysfs attribute group.
- Core behavior: `lp5569_post_init_device()` enables charge pump/clock/power-save settings, waits for startup busy to clear, then `lp5569_init_program_engine()` preloads a tiny engine program that points each engine at its MUX space and verifies all three engine interrupt bits.
- Diagnostics: `lp5569_led_open_test()` and `lp5569_led_short_test()` manipulate device mode/current/PWM, read `LED_FAULT1/2`, and expose results via `selftest`.
- Dependencies/integration: relies heavily on `leds-lp55xx-common.[ch]` helpers for engine load/run/stop, brightness/current ops, firmware loading, sysfs attribute macros, and generic probe/remove; also depends on DT match `ti,lp5569`.
- Risks/study notes: short-test enable call uses `lp55xx_update_bits(..., LP5569_LED_OPEN_TEST, LP5569_LED_SHORT_TEST)`, which looks suspicious because mask and value target different bits; self-test restores current/brightness by walking `led++`, so the first `lp55xx_led` must represent a contiguous channel array from `i2c_get_clientdata()`.

## `sources/bpf-next/drivers/leds/leds-lp55xx-common.c`
- Purpose: shared implementation for TI LP55xx-family programmable LED engines. It provides register I/O wrappers, engine state transitions, firmware/program-memory loading, LED registration, sysfs controls, DT parsing, and common probe/remove.
- Important symbols/config: engine mode/exec macros (`LP55xx_MODE_*`, `LP55xx_EXEC_*`), program paging helpers, `LP55xx_MAX_PROGRAM_LENGTH`, generic sysfs handlers (`engine*_mode`, `engine*_load`, `engine*_leds`, master faders).
- Core behavior: `lp55xx_load_engine()`, `lp55xx_run_engine_common()`, `lp55xx_stop_engine()`, `lp55xx_stop_all_engine()`, `lp55xx_update_program_memory()` implement the programmable engine lifecycle; firmware is expected as ASCII hex and is loaded asynchronously via `request_firmware_nowait()`.
- Integration role: chip drivers supply `struct lp55xx_device_config`; this file uses it to abstract per-chip register layout, paging, current/brightness ops, engine-run callback, and extra sysfs groups. `lp55xx_probe()` is the main entrypoint used by LP5569/LP8501-style drivers.
- Dependencies: I2C SMBus, LED class and multicolor framework, firmware loader, GPIO/clock helpers, DT parser for `label`, `ti,charge-pump-mode`, per-LED children, and optional enable GPIO.
- Risks/study notes: firmware parser accepts ASCII bytes separated by whitespace and requires even byte count; per-chip bugs can surface through wrong `cfg` fields; engine sysfs and firmware loading share `chip->engine_idx`, so locking discipline matters; some cleanup paths rely on devm while sysfs groups are manually created/removed.

## `sources/bpf-next/drivers/leds/leds-lp55xx-common.h`
- Purpose: public interface and data model for the LP55xx common layer.
- Important symbols: `LP55xx_BYTES_PER_PAGE`, engine index/mode enums, sysfs attribute-generation macros (`LP55XX_DEV_ATTR_ENGINE_*`, `LP55XX_DEV_ATTR_MASTER_FADER`), and the core structs `lp55xx_reg`, `lp55xx_device_config`, `lp55xx_engine`, `lp55xx_chip`, `lp55xx_led`.
- Integration role: chip drivers instantiate `lp55xx_device_config` and expose callbacks/register layout; common code consumes that to implement generic behavior.
- Dependencies: pulls in `linux/led-class-multicolor.h`; the rest of the contract assumes platform data type `struct lp55xx_platform_data` from `<linux/platform_data/leds-lp55xx.h>`.
- Risks/study notes: `lp55xx_device_config` mixes addresses, shifts, and masks in `lp55xx_reg` unions, so incorrect initializer fields are easy to write; `lp55xx_chip.engines` is sized by `LP55XX_ENGINE_MAX`, which is numerically `3`, matching the three supported engines.

## `sources/bpf-next/drivers/leds/leds-lp8501.c`
- Purpose: LP8501-specific wrapper around the common LP55xx core.
- Important symbols/config: LP8501 register map, `LP8501_PAGES_PER_ENGINE=1`, `LP8501_MAX_LEDS=9`, `lp8501_cfg`.
- Core behavior: `lp8501_post_init_device()` powers up the device, selects internal vs external clock, sets charge-pump mode and per-output power selection; `lp8501_run_engine()` stops all engines and channels on disable, otherwise delegates to `lp55xx_run_engine_common()`.
- Integration role: wires `lp55xx_probe`/`lp55xx_remove` into an `i2c_driver` with OF compatible `ti,lp8501`.
- Dependencies: `leds-lp55xx-common.h`, LP55xx platform data, I2C/OF/LED frameworks.
- Risks/study notes: `reg_exec` is mapped to `LP8501_REG_ENABLE`, so correct common-engine behavior depends on LP8501’s unusual register layout being represented properly in `lp8501_cfg`.

## `sources/bpf-next/drivers/leds/leds-lp8788.c`
- Purpose: platform driver for the keyboard/key LED backed by LP8788 ISINK hardware within an MFD.
- Important symbols/config: `struct lp8788_led`, `struct lp8788_led_config`, `default_led_config`, `MAX_BRIGHTNESS = LP8788_ISINK_MAX_PWM`.
- Core behavior: `lp8788_led_init_device()` programs scale and current output for a selected ISINK channel; `lp8788_brightness_set()` writes PWM for ISINK1/2/3 and toggles sink enable when brightness crosses zero.
- Integration role: child driver under the LP8788 MFD, pulling parent `struct lp8788 *` and optional `lp8788_led_platform_data`.
- Dependencies: `linux/mfd/lp8788.h`, `lp8788-isink.h`, LED class framework, platform bus.
- Risks/study notes: only ISINK 1..3 are accepted in brightness setting; unsupported `isink_num` returns `-EINVAL`. Locking is per LED instance, not global to all LP8788 consumers.

## `sources/bpf-next/drivers/leds/leds-lp8860.c`
- Purpose: I2C LED driver for TI LP8860 display-cluster/backlight-style hardware, using regmap.
- Important symbols/config: dense register map including EEPROM area, module parameter `program_eeprom`, `lp8860_eeprom_disp_regs` static programming table, `lp8860_regmap_config`.
- Core behavior: `lp8860_brightness_set()` scales LED brightness to a 16-bit display brightness value written across `DISP_CL1_BRT_MSB/LSB`; `lp8860_fault_check()` reads and clears FAULT/LED_FAULT; optional `lp8860_program_eeprom()` unlocks and bulk-programs EEPROM.
- Integration role: standalone `i2c_driver`; probe sets up optional enable GPIO, optional `vled` regulator, a single child LED node via `devm_led_classdev_register_ext`.
- Dependencies: regmap, regulator, GPIO, OF child LED definition.
- Risks/study notes: EEPROM programming is user-controlled via module param and can consume limited reprogram cycles; driver only uses the first available child node; it does not expose per-channel CL2/CL3/CL4 controls despite register definitions.

## `sources/bpf-next/drivers/leds/leds-lp8864.c`
- Purpose: I2C LED driver for TI LP8864/LP8866, focused on a single brightness-controlled display cluster LED interface.
- Important symbols/config: 16-bit regmap (`val_bits = 16`, little-endian), `LP8864_BRT_CONTROL`, `LP8864_USER_CONFIG1`, status-message tables, `led_status_mask`.
- Core behavior: `lp8864_fault_check()` decodes supply/boost/LED status registers, logs warnings, clears writable fault bits, and suppresses repeated logging for sticky power-cycle faults; brightness is a scaled 16-bit write to `LP8864_BRT_CONTROL`.
- Integration role: probe enables regulator/GPIO, switches brightness mode to register-controlled (`LP8864_BRT_MODE_REG`), verifies faults, then registers one LED child.
- Dependencies: regmap/regulator/GPIO/OF/LED core.
- Risks/study notes: only the first available child node is used; status handling deliberately writes back broad values to clear writable bits and ignores RO bits; no locking around brightness/fault paths, relying on regmap/device serialization.

## `sources/bpf-next/drivers/leds/leds-lt3593.c`
- Purpose: platform LED driver for LT3593, which encodes brightness by pulsing a single control GPIO.
- Important symbols/config: `struct lt3593_led_data`, `lt3593_led_set()`, `LED_LT3593_NAME`.
- Core behavior: brightness `0` drives GPIO low; nonzero brightness is translated to a number of falling-edge pulses (`32 - value*32/255`). Zero pulses means a full reset/re-enable sequence for max current.
- Integration role: probe expects exactly one LED child node and one GPIO named `lltc,ctrl`; registers one LED via `devm_led_classdev_register_ext`.
- Dependencies: GPIO descriptors, fwnode LED init data, platform bus.
- Risks/study notes: timing is hard-coded with `udelay(1)`/`mdelay(1)`; driver assumes pulse timing is safe in this context and does not provide `brightness_get`.

## `sources/bpf-next/drivers/leds/leds-max5970.c`
- Purpose: platform LED driver for MAX5970/MAX5978 hot-swap controller LEDs via parent regmap.
- Important symbols/config: `struct max5970_led`, `MAX5970_REG_LED_FLASH`, `MAX5970_NUM_LEDS`.
- Core behavior: brightness is binary; `max5970_led_set_brightness()` clears or sets the bit for the given LED index in the flash/LED control register.
- Integration role: probe walks the parent device’s `leds` child node, creates one `led_classdev` per child `reg`, and binds to parent regmap from the MFD/core device.
- Dependencies: `linux/mfd/max5970.h`, regmap, firmware node helpers.
- Risks/study notes: returns the last registration result; if no valid LED nodes are found, probe returns `-ENODEV`. LED polarity is inverted in code terms (`!brightness ? BIT(index) : 0`), so hardware “1 means off” is assumed.

## `sources/bpf-next/drivers/leds/leds-max77650.c`
- Purpose: platform LED driver for up to three MAX77650/77651 PMIC LEDs.
- Important symbols/config: register base pairs `LED_A_BASE`/`LED_B_BASE`, enable/brightness masks, `MAX77650_LED_TOP_DEFAULT`.
- Core behavior: `max77650_led_brightness_set()` writes enable bits plus 5-bit brightness into per-LED A registers; probe initializes each configured LED’s A/B registers to defaults and finally enables master LED control in `MAX77650_REG_CNFG_LED_TOP`.
- Integration role: child driver of the MAX77650 MFD using parent regmap; one child node per LED (`reg` 0..2).
- Dependencies: `linux/mfd/max77650.h`, regmap, fwnode-based LED registration.
- Risks/study notes: probe rejects zero or >3 child nodes; brightness defaults are register-programmed after LED registration, so initial visible state is defined in software, not inherited.

## `sources/bpf-next/drivers/leds/leds-max77705.c`
- Purpose: MAX77705 RGB/single-color LED driver with multicolor support and hardware blink programming.
- Important symbols/config: `struct max77705_led`, `max77705_leds_regmap_config`, blink timing macros from `max77705-private.h`, `MAX77705_LED_NUM_LEDS=4`.
- Core behavior: `max77705_rgb_blink()` maps user delays onto compact hardware timing fields; `max77705_led_brightness_set()` iterates sub-LED channels, writes brightness registers, and toggles channel enable bits in `LEDEN`.
- Integration role: platform child driver creating its own regmap on the parent I2C client; supports either RGB composite LEDs (`color = LED_COLOR_ID_RGB` with child subnodes) or single-color LEDs.
- Dependencies: multicolor LED framework, MAX77705 private register definitions, fwnode child parsing.
- Risks/study notes: `max77705_add_led()` ignores the return value of `max77705_parse_subled()` in the single-color path; all LEDs share one blink register (`LEDBLNK`), so blink behavior is effectively device-global.

## `sources/bpf-next/drivers/leds/leds-max8997.c`
- Purpose: platform driver for MAX8997 flash/movie LEDs with runtime-selectable mode via sysfs.
- Important symbols/config: current masks/shifts for flash/movie, LED0/LED1 mode masks, `struct max8997_led`, sysfs `mode` attribute.
- Core behavior: `max8997_led_set_mode()` programs `LEN_CNTL` for FLASH, MOVIE, or pin-control modes and adjusts `max_brightness`; `max8997_led_set_current()` writes current fields to flash/movie current registers; brightness callback also controls boost enable.
- Integration role: child platform driver under MAX8997 MFD, with per-instance ID selecting LED0/LED1.
- Dependencies: MAX8997 private APIs (`max8997_update_reg`), platform data for initial mode/brightness.
- Risks/study notes: brightness callback is non-blocking and unguarded, while mode sysfs uses a mutex; sysfs parsing is string-prefix based and silently maps unknown strings to `MAX8997_NONE`.

## `sources/bpf-next/drivers/leds/leds-mc13783.c`
- Purpose: shared platform LED driver for Freescale/NXP MC13783, MC13892, and MC34708 PMIC families.
- Important symbols/config: `mc13xxx_led_devtype`, per-chip `*_led_devtype` tables, `mc13xxx_max_brightness()`, DT helper `mc13xxx_led_probe_dt()`.
- Core behavior: `mc13xxx_led_set()` computes register index and bit shift from logical LED ID and updates the relevant LED control register via `mc13xxx_reg_rmw`.
- Integration role: one platform driver keyed by `platform_device_id.driver_data` to select device-specific LED ranges/register bases; supports both legacy platform data and DT child parsing under parent `leds` node.
- Dependencies: `linux/mfd/mc13xxx.h`, platform data structures, direct register write APIs from the PMIC core.
- Risks/study notes: LED-to-register mapping is entirely hard-coded in large switch statements; invalid IDs hit `BUG()`, so data/model mismatch is fatal.

## `sources/bpf-next/drivers/leds/leds-menf21bmc.c`
- Purpose: platform LED driver for four board-management-controller LEDs on MEN 14F021P00.
- Important symbols/config: static global `leds[]` table with fixed names and bit positions, `BMC_CMD_LED_GET_SET`.
- Core behavior: `menf21bmc_led_set()` reads the shared LED byte over SMBus, sets/clears one bit, and writes it back under a global mutex.
- Integration role: platform child of an I2C device; probe binds all four static LED instances to the parent I2C client.
- Dependencies: SMBus byte data operations, LED core, platform bus.
- Risks/study notes: uses a static global LED array and global mutex, so multiple instances would alias shared state; write result is ignored.

## `sources/bpf-next/drivers/leds/leds-mlxcpld.c`
- Purpose: Mellanox board LED driver using direct LPC/CPLD I/O rather than regmap.
- Important symbols/config: hard-coded color codes/blink offsets, profile tables `mlxcpld_led_default_profile` and `_msn2100_profile`, DMI-based platform detection.
- Core behavior: low/high nibble of CPLD registers encode LED color/blink mode; `mlxcpld_led_store_hw()` reads a CPLD byte with `inb`, updates one nibble, writes it back with `outb`; blink supports only 3 Hz or 6 Hz.
- Integration role: module init performs DMI vendor check, creates a simple platform device, then probes a platform driver that allocates LEDs from a chosen profile.
- Dependencies: x86 I/O port access, DMI, platform device self-registration, LED class.
- Risks/study notes: driver keeps global singleton state (`mlxcpld_led`); profiles are board-specific and compiled in; direct port I/O and self-created platform device make this tightly platform-bound.

## `sources/bpf-next/drivers/leds/leds-mlxreg.c`
- Purpose: Mellanox regmap-backed LED driver using generic platform data (`mlxreg_core_platform_data`).
- Important symbols/config: solid/blink color codes, `mlxreg_led_data`, `mlxreg_led_priv_data`, capability handling via `MLXREG_LED_CAPABILITY_CLEAR`.
- Core behavior: `mlxreg_led_store_hw()` and `_get_hw()` update/read nibble-encoded LED state in parent registers using regmap plus `rol32`/`ror32` bit placement; blink only supports solid/3 Hz/6 Hz hardware patterns.
- Integration role: generic platform driver consuming prebuilt platform data, typically from other Mellanox board code.
- Dependencies: `linux/platform_data/mlxreg.h`, regmap, platform bus.
- Risks/study notes: LED color is inferred from `label` substrings (`red`, `orange`, `amber`, else green); capability bits overload the `bit` field with both capability flag and nibble offset, so correctness depends on external pdata construction.

## `sources/bpf-next/drivers/leds/leds-mt6323.c`
- Purpose: Mediatek PMIC LED/WLED driver supporting MT6323, MT6331, and MT6332 variants.
- Important symbols/config: extensive register-field macros for clock gating, ISINK dimming, WLED enable; per-chip tables `mt6323_registers`, `mt6331_registers`, `mt6332_registers`; hardware spec tables in `mt6323_hwspec`.
- Core behavior: for ISINK LEDs, brightness and blink are implemented by enabling clocks/channels and programming `ISINK_CON0/1/2`; for WLEDs, probe/toggle enables paired channels and shared clocks only, with brightness tracked in software.
- Integration role: platform driver matched by OF compatible, using parent `mt6397_chip->regmap`; child nodes define LED `reg` plus optional `mediatek,is-wled`.
- Dependencies: regmap, MT6397 core, OF LED child parsing, LED default-state helpers.
- Risks/study notes: WLED path does not program analog brightness registers, only on/off state; remove path loops with `for (i = 0; leds->led[i]; i++)`, which assumes dense low-index allocation; direct `mutex_init`/`mutex_destroy` used instead of devm mutex.

## `sources/bpf-next/drivers/leds/leds-net48xx.c`
- Purpose: minimal platform LED driver for the Soekris net48xx error LED.
- Important symbols/config: fixed GPIO number `NET48XX_ERROR_LED_GPIO=20`, static `net48xx_error_led`.
- Core behavior: brightness callback toggles the NSC/SCx200 GPIO line; module init registers a platform driver and self-created platform device if `scx200_gpio_ops.dev` exists.
- Integration role: standalone platform device/driver pair layered on top of the `scx200_gpio` subsystem.
- Dependencies: `linux/scx200_gpio.h`, `linux/nsc_gpio.h`, platform self-registration.
- Risks/study notes: single fixed LED only; init path depends on another driver populating `scx200_gpio_ops.dev`.

## `sources/bpf-next/drivers/leds/leds-netxbig.c`
- Purpose: LED driver for LaCie 2Big/5Big boards using a GPIO extension bus and board-described mode tables.
- Important symbols/config: `netxbig_gpio_ext`, `netxbig_led_mode` enum, timer table `netxbig_led_timer`, per-LED template `netxbig_led`.
- Core behavior: GPIO extension logic multiplexes address/data/enable lines to write board CPLD/register state; each LED has a mode register, brightness register, and optional SATA activity mode exposed via `sata` sysfs attribute.
- Integration role: probe parses DT for a `gpio-ext` phandle, optional `timers` array, and child LED nodes defining `mode-addr`, `bright-addr`, `max-brightness`, and `mode-val` pairs.
- Dependencies: GPIO descriptors obtained from another platform device, OF helpers, LED core.
- Risks/study notes: no hardware readback, so initial `brightness`/`sata` sysfs state may not match actual hardware; shared brightness registers across SATA LEDs are explicitly called out.

## `sources/bpf-next/drivers/leds/leds-nic78bx.c`
- Purpose: ACPI/platform LED driver for four NI PXI user LEDs on NIC78BX hardware via I/O ports.
- Important symbols/config: register lock/unlock values, per-LED bit/mask definitions, static `nic78bx_leds[]`.
- Core behavior: `nic78bx_brightness_set()` updates a shared LED control port under spinlock, ensuring only one color bit within a user LED mask is active; probe requests I/O region, registers an action to relock the LED register on cleanup, registers LEDs, then unlocks the register.
- Integration role: ACPI-matched platform driver (`NIC78B3`) with direct port I/O.
- Dependencies: IORESOURCE_IO, `inb/outb`, platform resources, LED class.
- Risks/study notes: static LED array means per-device data pointers are overwritten if multiple devices ever appear; unlock happens only after LEDs register successfully.

## `sources/bpf-next/drivers/leds/leds-ns2.c`
- Purpose: dual-GPIO LED driver for LaCie Network Space v2-style CPLD-controlled LEDs.
- Important symbols/config: `ns2_led_modval` packed mode map, `NS_V2_LED_{OFF,ON,SATA}`, per-LED `sata` sysfs attribute.
- Core behavior: each LED mode is encoded by a `(cmd_level, slow_level)` pair from `modes-map`; brightness chooses OFF/ON/SATA depending on current `sata` flag, and current hardware mode is probed at registration time.
- Integration role: probe walks child fwnodes and registers one LED per child, each with `cmd` and `slow` GPIOs plus mode map from firmware properties.
- Dependencies: GPIO descriptors, firmware node property parsing, optional sleeping GPIO handling.
- Risks/study notes: driver assumes mode mapping fully covers current hardware state; `modes-map` is read by casting into a packed struct array, so layout assumptions are explicit and brittle.

## `sources/bpf-next/drivers/leds/leds-ot200.c`
- Purpose: platform LED driver for Bachmann OT200 front/back panel LEDs using raw I/O ports.
- Important symbols/config: static `leds[]` table maps ten named LEDs to ports `0x49` or `0x5a` plus bit masks; global cached bytes `leds_back` and `leds_front`.
- Core behavior: `ot200_led_brightness_set()` updates the cached byte for the relevant port under spinlock and writes it with `outb`; probe registers all LEDs and seeds hardware state to “front off, init on”.
- Integration role: simple platform driver with no DT/ACPI parsing.
- Dependencies: port I/O, LED class, platform bus.
- Risks/study notes: cache is required because hardware state cannot be read back; static global arrays/state imply singleton assumptions.

## `sources/bpf-next/drivers/leds/leds-pca9532.c`
- Purpose: driver for NXP PCA9530/31/32/33 LED dimmers, including optional GPIO and beeper support.
- Important symbols/config: chip-size-dependent register macros, `struct pca9532_data`, per-chip `pca9532_chip_info_tbl`, PWM/PSC shared resources, optional `CONFIG_LEDS_PCA9532_GPIO`.
- Core behavior: LEDs can be OFF/ON/PWM0/PWM1; `pca9532_calcpwm()` averages requested brightness for all LEDs sharing PWM0, `pca9532_set_blink()` programs shared PWM1 for hardware blink, and `PCA9532_TYPE_N2100_BEEP` repurposes PWM1 for an input-beeper device.
- Integration role: I2C driver with either platform data or DT-populated pdata (`nxp,pwm`, `nxp,psc`, child labels/types/default-state). Can also expose chip pins as GPIOs.
- Dependencies: SMBus byte ops, LED core, input subsystem, workqueue, optional gpiolib.
- Risks/study notes: PWM resources are globally shared and compromise per-LED independence; if beeper is enabled, hardware blink is disabled for LEDs; many SMBus writes ignore error handling.

## `sources/bpf-next/drivers/leds/leds-pca955x.c`
- Purpose: driver for PCA9550/51/52/53 and IBM PCA9552 LED drivers, with optional GPIO mode.
- Important symbols/config: chip definitions (`bits`, valid slave address mask, blink divisor), selector states `PCA955X_LS_*`, runtime bitmaps `active_blink` and `active_pins`.
- Core behavior: LED selector registers choose ON/OFF/PWM0/PWM1; hardware blink uses shared PWM0 and a single global blink period; variable brightness uses PWM1 and therefore also becomes chip-global.
- Integration role: I2C driver with DT child parsing or platform data; can also register a gpiochip for unclaimed pins.
- Dependencies: SMBus byte ops, LED core, gpiolib, fwnode/OF helpers, DT binding `leds-pca955x.h`.
- Risks/study notes: only one hardware blink period can exist at once; GPIO requests are tracked with a bitmap to avoid overlap with LEDs; address validity is enforced against chip type at probe.

## `sources/bpf-next/drivers/leds/leds-pca963x.c`
- Purpose: driver for PCA9632/33/34/35 LED controllers with optional hardware blinking.
- Important symbols/config: `pca963x_chipdef` with per-chip register bases and LED count, group PWM/frequency registers, `nxp,hw-blink`, `nxp,period-scale`, `nxp,totem-pole`, `nxp,inverted-out`.
- Core behavior: per-LED brightness uses dedicated PWM registers; hardware blink uses group PWM/frequency, so all blinking LEDs share one timing profile. Suspend/resume toggles `MODE1_SLEEP`.
- Integration role: I2C driver that requires child LED nodes and registers them with `devm_led_classdev_register_ext`.
- Dependencies: SMBus byte ops, device properties/OF, LED core with PM ops.
- Risks/study notes: blink semantics intentionally violate per-LED independence because hardware is global; probe powers the chip down initially and clears all LEDOUT registers before LED registration.

## `sources/bpf-next/drivers/leds/leds-pca995x.c`
- Purpose: regmap-based driver for NXP PCA9952/PCA9955B/PCA9956B LED drivers.
- Important symbols/config: `pca995x_chipdef` (`num_leds`, `pwm_base`, `irefall`), `PCA995X_LEDOUT0`, `PCA995X_IREFALL_HALF_CFG`.
- Core behavior: brightness `FULL` selects direct-on mode, `OFF` selects off mode, intermediate values write a per-channel PWM register and switch that channel to PWM mode.
- Integration role: I2C driver expecting firmware child nodes with `reg`; probe registers LEDs, sets MODE1 normal mode, and programs global output current via `IREFALL`.
- Dependencies: regmap, fwnode child walking, LED class.
- Risks/study notes: `chipdef->num_leds` is not used to bound child `reg` against the device-specific output count; probe iterates `PCA995X_MAX_OUTPUTS` slots, so invalid child definitions can target unused channels unless caught externally.

## `sources/bpf-next/drivers/leds/leds-pm8058.c`
- Purpose: Qualcomm PM8058 LED platform driver for common, keypad, and flash LED register layouts.
- Important symbols/config: LED type constants/masks/shifts, `struct pm8058_led`, OF match data selecting LED type.
- Core behavior: brightness maps directly into bitfields of a parent regmap register; max brightness is 31 for common LEDs and 15 for keypad/flash LEDs; probe also applies DT default state (`on`, `keep`, or off).
- Integration role: OF-matched platform child using parent regmap and per-node `reg` property.
- Dependencies: regmap, OF LED helpers, platform bus.
- Risks/study notes: `pm8058_led_set()` logs via `pr_err()` rather than device-scoped logging; invalid `ledtype` silently yields no mask/value update.

## `sources/bpf-next/drivers/leds/leds-powernv.c`
- Purpose: PowerNV firmware-backed LED driver that maps OPAL slot LEDs into Linux LED class devices.
- Important symbols/config: `led_type_map` from OPAL slot LED types to names (`identify`, `fault`, `attention`), `powernv_led_common`, per-LED `loc_code`.
- Core behavior: brightness set/get translate to OPAL `opal_leds_set_ind()` / `opal_leds_get_ind()` calls; set path uses async OPAL tokens and waits for completion under a global mutex.
- Integration role: OF platform driver matching `ibm,opal-v3-led`; probe looks up `/ibm,opal/leds` and registers one LED classdev per listed LED type under each child location code.
- Dependencies: OPAL firmware API, OF property walking (`led-types` string list), LED core.
- Risks/study notes: unload intentionally does not reset hardware LEDs because firmware and service processor can own state; classdev names are built as `loc_code:type`, so location-code stability matters for userspace.
