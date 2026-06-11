## `sources/bpf-next/include/linux/mfd/lp8788.h`
- Purpose: public MFD interface for TI LP8788, defining child device names, interrupt IDs, platform-data contracts, and small regmap/IRQ helper prototypes.
- Important symbols: `LP8788_DEV_*` child names, regulator counts (`LP8788_NUM_*`), `enum lp8788_int_id` with sparse numbering across three interrupt registers, ADC/backlight/current-sink enums, and `struct lp8788_platform_data` aggregating regulator/charger/RTC/LED/vibrator/ADC configuration.
- Dependencies: `irqdomain.h`, `regmap.h`, plus externally defined `struct regulator_init_data`, `struct iio_map`, `struct device`.
- Integration role: board code or parent driver fills `lp8788_platform_data`; child drivers can key off named MFD cells and shared `struct lp8788`; common helpers abstract byte/multi-byte register access and IRQ setup.
- Risks/study notes: several callbacks and pdata pointers are optional and lifetime-sensitive; interrupt enum has a manual jump to `17`, so array indexing must respect hardware numbering rather than enum position; comments reveal charger register range assumptions (`0x11..0x1C`) worth checking in implementation.

## `sources/bpf-next/include/linux/mfd/lpc_ich.h`
- Purpose: shared metadata for Intel LPC/ICH MFD support, mainly GPIO/TCO/SPI capability description.
- Important symbols: resource indices `ICH_RES_GPIO`/`ICH_RES_GPE0`, `enum lpc_gpio_versions`, and `struct lpc_ich_info` carrying device name, iTCO version, GPIO flavor, Intel SPI type, optional GPIO descriptor table, and `use_gpio`.
- Dependencies: `linux/platform_data/x86/spi-intel.h` for `enum intel_spi_type`; forward declarations for `struct lpc_ich_gpio_info` and `struct software_node`.
- Integration role: likely used by PCI/LPC probe tables to describe per-chip wiring and decide which subdevices/features to instantiate.
- Risks/study notes: `name[32]` is fixed-size, so table initializers must fit; `use_gpio` is `u8` but semantically boolean-like; this header is descriptive only, so behavior depends on consuming tables and probe code not shown.

## `sources/bpf-next/include/linux/mfd/macsmc.h`
- Purpose: core API for Apple SMC access on Apple Silicon, including key encoding, boot state, shared device state, and typed read/write helpers.
- Important symbols: `smc_key`, `SMC_KEY()`/`_SMC_KEY()` for FourCC packing, `struct apple_smc_key_info`, `enum apple_smc_boot_stage`, `struct apple_smc`, and exported APIs `apple_smc_read/write/rw/get_key_*`.
- Dependencies: `linux/soc/apple/rtkit.h` and standard kernel sync primitives/types implied by the struct (`completion`, `mutex`, `spinlock_t`, notifier head, I/O memory).
- Integration role: child drivers can discover keys, query metadata, and issue typed SMC transactions; atomic mode explicitly supports shutdown/reboot paths where sleeping is forbidden.
- Risks/study notes: `APPLE_SMC_TYPE_OPS()` assumes low-level read/rw returns byte counts, not just `0/-errno`; atomic mode disables all other functions per comment, so callers must serialize carefully; key ordering/endian comments are crucial because the API intentionally treats FourCCs as natural-order `u32`.

## `sources/bpf-next/include/linux/mfd/madera/core.h`
- Purpose: internal shared state for Cirrus Logic Madera codec MFD drivers.
- Important symbols: `enum madera_type`, master-clock indices, GPIO function ID macros, notifier event bits, and `struct madera` with regmaps, supply/clock handles, IRQ chip linkage, DAPM linkage, headphone state, and notifier chain.
- Dependencies: clock, GPIO consumer, IRQ, regmap, regulators, mutexes, notifier infrastructure, and `madera/pdata.h`.
- Integration role: central object passed among MFD children for audio, IRQ, GPIO, micbias, and power-management coordination; GPIO function macros are the canonical mux values used by pin/GPIO code.
- Risks/study notes: this is internal-state heavy and spans many subsystems, so lock ordering around `dapm_ptr_lock`, notifier callbacks, and IRQ handling matters; `out_clamp`/`out_shorted` arrays are sized to `MADERA_MAX_HP_OUTPUT`, not total outputs.

## `sources/bpf-next/include/linux/mfd/madera/pdata.h`
- Purpose: board/platform configuration interface for Madera codecs.
- Important symbols: `struct madera_pdata` containing reset GPIO, LDO1/MICVDD regulator pdata, primary IRQ flags, GPIO base, `pinctrl_map` array for GPIO configs, general-purpose switch (`gpsw`) settings, and nested `madera_codec_pdata`.
- Dependencies: Arizona regulator pdata headers, `regulator/machine.h`, `sound/madera-pdata.h`, plus forward declarations for `gpio_desc` and `pinctrl_map`.
- Integration role: populated by firmware/platform glue before codec/MFD initialization so core code can configure rails, reset, pin muxing, and codec-specific policy.
- Risks/study notes: `gpio_configs` references pinctrl mappings by pointer, so storage lifetime must outlive probe; `gpsw` values are raw datasheet field encodings, not abstract enums, which makes board mistakes easy.

## `sources/bpf-next/include/linux/mfd/madera/registers.h`
- Purpose: register map and bitfield catalog for Madera-family codecs, covering common and chip-specific register addresses plus per-field masks/shifts.
- Important symbols: thousands of `MADERA_*`, `CS47L*_*`, and related macros spanning clocks/FLLs, micbias, headphone detect, inputs/outputs, AIFs, Slimbus, DSP/ASRC/ISRC/DFC blocks, GPIOs, IRQs, OTP, and bitfield masks/shifts.
- Dependencies: none beyond preprocessor; this is a pure ABI/hardware-definition header.
- Integration role: canonical source for register programming across all Madera subdrivers; chip-specific aliases show how a shared driver can target multiple silicon variants with slightly different maps.
- Risks/study notes: several addresses are intentionally aliased across chips (`CS47L92_*` vs `MADERA_*`), so callers must pick macros appropriate to `madera->type`; the file mixes 16-bit register-space addresses with large DSP/OTP addresses, so regmap configuration width/range handling is critical; study by subsystem block rather than linearly because the file is auto-generated style data, not logic.

## `sources/bpf-next/include/linux/mfd/max14577-private.h`
- Purpose: internal register/IRQ/limit definitions and convenience regmap helpers for MAX14577/MAX77836 MFD support.
- Important symbols: I2C slave addresses, `enum maxim_device_type`, register enums for MUIC/charger/PMIC/fuel gauge, charger-type enum with MAX77836-specific remapped values, many register-field macros, current/voltage limit constants, `enum max14577_irq`, `struct max14577`, and inline regmap wrappers.
- Dependencies: `i2c.h`, `regmap.h`, and regmap IRQ framework via forward-declared `struct regmap_irq_chip_data`.
- Integration role: gives internal drivers a unified view of shared blocks while hiding raw register access behind thin wrappers; the combined charger-type enum is explicitly used to normalize two related chips with incompatible encoded values.
- Risks/study notes: mixed-chip support is the main footgun: some bit positions/macros have different meanings on MAX14577 vs MAX77836; helper `max14577_read_reg()` writes `*dest` even if `regmap_read()` fails, so callers should rely on return code first; constants encode hardware limits used for regulator/charger value translation.

## `sources/bpf-next/include/linux/mfd/max14577.h`
- Purpose: public-facing platform and regulator definitions for MAX14577/MAX77836.
- Important symbols: regulator ID enums for both chips, `struct max14577_regulator_platform_data`, `struct max14577_charger_platform_data`, `struct max14577_platform_data`, `struct maxim_charger_current`, and exported `maxim_charger_currents[]` / `maxim_charger_calc_reg_current()`.
- Dependencies: `linux/regulator/consumer.h` and DT type `struct device_node`.
- Integration role: board/DT glue passes regulator and GPIO-control configuration into the MFD; charger drivers can use the shared current-limit descriptor and conversion helper.
- Risks/study notes: the platform data still exposes callback-based GPIO control (`set_gpio_pogo_*`), so users must coordinate legacy board code with newer firmware-driven models; the public header depends on private register-limit tables elsewhere for actual behavior.

## `sources/bpf-next/include/linux/mfd/max5970.h`
- Purpose: hardware definition header for MAX5970/MAX5978 hot-swap/regulator monitoring blocks.
- Important symbols: switch/LED counts, per-channel register address macros, monitor range extraction helpers (`MAX5970_MON()`), warning/critical threshold register address macros, status/fault bit definitions, channel enable macros, and ADC constants.
- Dependencies: `linux/regmap.h`; otherwise macro-only.
- Integration role: lets MFD/HWMON/regulator code derive per-channel register offsets and decode shared status registers without duplicating arithmetic.
- Risks/study notes: many macros take channel numbers and assume the caller respects chip-specific channel count (`MAX5970_NUM_SWITCHES` vs `MAX5978_NUM_SWITCHES`); `MAX5970_VAL2REG_*` split a 10-bit value across H/L register fragments, which is easy to misuse if unit scaling is not handled consistently.

## `sources/bpf-next/include/linux/mfd/max7360.h`
- Purpose: register/bitfield definition header for MAX7360 keypad/GPIO/PWM/rotary controller.
- Important symbols: keypad geometry constants, GPIO/GPO/PWM counts, register addresses for keypad and GPIO blocks, FIFO/keycode masks, config bits (`MAX7360_CFG_*`), autosleep encodings, rotary/GPIO config bits, interrupt selectors, and internal IRQ count.
- Dependencies: `linux/bits.h`.
- Integration role: supports multiple child roles from one chip: keypad matrix scanning, GPIO/GPO control, PWM outputs, and rotary encoder interrupts.
- Risks/study notes: port and interrupt semantics are multiplexed and dense; `MAX7360_PORT_RTR_PIN` reserves the last PWM-capable port for rotary use, hinting at resource conflicts; register reset behavior around `MAX7360_REG_GPIOCFG` bit 3 is documented only in comments, so writes there are destructive to multiple GPIO registers.

## `sources/bpf-next/include/linux/mfd/max77541.h`
- Purpose: compact core definition header for MAX77540/MAX77541 PMIC/regulator/ADC MFD support.
- Important symbols: top-level and buck interrupt registers/bits, enable/VOUT/CFG registers for two bucks, ADC interrupt/data registers, questionable `*_MASK` register defines all set to `0x00`, chip ID enum `max7754x_ids`, and `struct max77541`.
- Dependencies: `linux/bits.h`, `linux/types.h`, regmap and I2C forward declarations.
- Integration role: central state object holds regmap plus separate regmap-IRQ chip handles for composite interrupt domains; macros support regulator and ADC child drivers.
- Risks/study notes: `MAX77541_REG_INT_SRC_MASK`, `MAX77541_REG_TOPSYS_INT_MASK`, and `MAX77541_REG_BUCK_INT_MASK` all equal `0x00`, which may be intentional placeholders or a bug; any user should verify against implementation/datasheet before trusting those register addresses.

## `sources/bpf-next/include/linux/mfd/max77620.h`
- Purpose: broad register/bitfield definition header for MAX77620/MAX20024/MAX77663 PMIC family, spanning power rails, GPIO, FPS sequencing, watchdog, on/off logic, and interrupts.
- Important symbols: exhaustive register addresses, voltage masks, FPS field encodings and timing bounds, GPIO config bits, watchdog/onoff bits, BBC config fields, IRQ enumerations, GPIO enumeration, `enum max77620_fps_src`, `enum max77620_chip_id`, and `struct max77620_chip`.
- Dependencies: `linux/types.h` and regmap IRQ framework via forward declarations.
- Integration role: provides the common ABI for regulator, GPIO, RTC, and power-management child drivers; `struct max77620_chip` is the core shared state for interrupt routing and low-power/FPS policies.
- Risks/study notes: this header mixes three related chips with subtly different timing/feature semantics (`MAX20024` alternatives are scattered throughout), so code must branch on `chip_id`; many fields are raw encodings rather than enums, making policy code easy to get wrong; study the FPS section separately because it drives suspend/shutdown sequencing.

## `sources/bpf-next/include/linux/mfd/max77650.h`
- Purpose: minimal common register-ID header for MAX77650/MAX77651 charger, SBB, LDO, GPIO, and LED support.
- Important symbols: register addresses for interrupt, charger config, SBB/LDO, LED blocks; chip-ID helpers `MAX77650_CID_BITS()` and known CID constants for silicon variants.
- Dependencies: `linux/bits.h`.
- Integration role: a small shared header likely consumed by charger, regulator, LED, and MFD core code to identify the exact variant and locate block registers.
- Risks/study notes: there are no field masks beyond chip ID here, so most semantic decoding must live elsewhere; variant differentiation is purely by low nibble of `CID`, so callers must mask correctly.

## `sources/bpf-next/include/linux/mfd/max77686-private.h`
- Purpose: internal register maps, IRQ enums, and shared device state for MAX77686/MAX77802 PMIC+RTC support.
- Important symbols: large PMIC/RTC register enums for both chips, IRQ source/group enums, individual interrupt-number enums and bit masks, `struct max77686_dev`, and `enum max77686_types`.
- Dependencies: `i2c.h`, `regmap.h`, `module.h`, mutexes/regmap-IRQ types implied by the struct.
- Integration role: unifies two related PMICs under one internal core object with cached IRQ masks and a shared I2C/regmap interface for MFD children.
- Risks/study notes: the header defines RTC IRQ enum values starting again at zero after PMIC IRQs, so consumers must keep PMIC and RTC namespaces separate; dual-chip support means register numbering is not interchangeable despite similar naming.

## `sources/bpf-next/include/linux/mfd/max77686.h`
- Purpose: public regulator ID and opmode definitions for MAX77686/MAX77802.
- Important symbols: `enum max77686_regulators`, `enum max77802_regulators`, and `enum max77686_opmode`.
- Dependencies: `linux/regulator/consumer.h`.
- Integration role: regulator platform/consumer code can reference stable logical IDs independent of raw register addresses.
- Risks/study notes: IDs are dense logical enumerations, not hardware register offsets; MAX77802 omits some LDO numbers present in numbering scheme, so code must not assume contiguous “LDO1..N” physical presence.

## `sources/bpf-next/include/linux/mfd/max77693-common.h`
- Purpose: shared core device structure and type enum for MAX77693, MAX77705, and MAX77843 family drivers.
- Important symbols: `enum max77693_types` and `struct max77693_dev` holding per-subblock I2C clients, regmaps, regmap-IRQ chip handles, and primary IRQ.
- Dependencies: `i2c_client`, `regmap`, and regmap IRQ types via forward declarations/included headers elsewhere.
- Integration role: central MFD state spans PMIC, MUIC, haptic, charger, and LED blocks, with optional members depending on silicon variant.
- Risks/study notes: many fields are variant-specific (“Only MAX77693”, “Only MAX77843”, “Only MAX77705”), so users must gate access by `type`; the struct layout reveals the family has inconsistent slave-address partitioning across models.

## `sources/bpf-next/include/linux/mfd/max77693-private.h`
- Purpose: internal register definitions and bitfields for MAX77693 PMIC/charger/flash/MUIC/haptic support.
- Important symbols: PMIC/charger/MUIC/haptic register enums, flashlight current/timer/boost constants, charger state enums, numerous charger/MUIC field masks, interrupt-source bit masks, and IRQ enumerations for PMIC and MUIC domains.
- Dependencies: `linux/i2c.h`; this header is mostly macro/enum data.
- Integration role: supplies the low-level ABI for multiple child drivers: flash LED, charger, MUIC switch, and haptic; the interrupt grouping macros (`SRC_IRQ_*`) map top-level interrupt fanout.
- Risks/study notes: heavy register sharing and multiple interrupt domains make namespace confusion easy; some comments expose unit conversions and defaults that likely drive user-visible limits, so verify implementation uses the same scales; typo-like names such as `CHGDETREUN` appear in enums/macros and must be matched exactly by code.

## `sources/bpf-next/include/linux/mfd/max77693.h`
- Purpose: public platform-data and high-level enums for MAX77693.
- Important symbols: regulator IDs, `struct max77693_reg_data`, `struct max77693_muic_platform_data`, flash LED trigger/trigger-type/boost-mode enums, and `struct max77693_platform_data`.
- Dependencies: none explicit beyond basic kernel types implied by fields and the forward-referenced `struct max77693_led_platform_data`.
- Integration role: board code can pre-seed MUIC registers, choose default USB/UART routing, set cable-detect delay, and attach LED configuration.
- Risks/study notes: the header depends on a `max77693_led_platform_data` definition not visible here; `path_usb`/`path_uart` are raw policy integers rather than typed enums, so call sites need external conventions.

## `sources/bpf-next/include/linux/mfd/max77705-private.h`
- Purpose: register and status definitions for MAX77705 PMIC/charger/fuel-gauge/RGB LED family support.
- Important symbols: top-level IRQ-source bits, PMIC version/revision masks, RGB blink timing constants, `enum max77705_hw_rev`, register enums for PMIC/charger/fuel gauge/LED blocks, and battery/charge state enums.
- Dependencies: relies on `BIT`/`GENMASK` macros but does not include `linux/bits.h` directly in the visible snippet, so inclusion order likely matters.
- Integration role: shared private ABI for drivers handling charger, fuel gauge, LED, and haptics-related PMIC control on MAX77705.
- Risks/study notes: the 2025 copyright update suggests recent maintenance; verify include dependencies because the header itself lacks explicit `bits.h`; LED delay constants encode piecewise timing tables rather than one linear formula.

## `sources/bpf-next/include/linux/mfd/max77714.h`
- Purpose: compact register and interrupt definition header for MAX77714 PMIC.
- Important symbols: top interrupt registers/bits, 32 KHz status/config register fields, watchdog configuration bits in global/onoff config registers, and top-level interrupt enum.
- Dependencies: `linux/bits.h`.
- Integration role: supports core MFD logic plus clock/watchdog/RTC/GPIO/regulator children by defining the shared top-level register interface.
- Risks/study notes: comment notes `MAX77714_INT_TOPM` is writable despite datasheet claiming read-only, which is a critical behavioral correction; interrupt enum is positional only, so code must map it explicitly to hardware bits.

## `sources/bpf-next/include/linux/mfd/max77759.h`
- Purpose: core shared interface for MAX77759, covering top-level PMIC, MaxQ microcontroller, and charger blocks plus MaxQ command transport.
- Important symbols: PMIC/MaxQ/charger register maps and bitfields, charger detail/state enums, charger mode enum, `struct max77759`, flexible-array command/response structs using `__counted_by`, and exported `max77759_maxq_command()`.
- Dependencies: `completion.h`, `mutex.h`, `regmap.h`, plus flexible-array/counting support from modern kernel headers.
- Integration role: central MFD object holds separate regmaps for top, MaxQ, and charger; MaxQ command API serializes command/response traffic and exposes a generic mailbox-like mechanism for higher-level features such as GPIO/UIC/user-space operations.
- Risks/study notes: `MAX77759_MAXQ_REG_UIC_UIC_STATUS7` and `...STATUS8` are both defined as `0x6f` in the visible file, which looks suspicious and should be verified; MaxQ command serialization relies on `maxq_lock` and `cmd_done`, so interrupt/completion wiring is essential; charger detail enums are descriptive and should map directly to `CHG_DETAILS_*` field values rather than inferred policy.
