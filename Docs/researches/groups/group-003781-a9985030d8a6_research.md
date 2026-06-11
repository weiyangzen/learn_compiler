## `sources/bpf-next/include/linux/mfd/tps65010.h`
- Purpose: legacy TPS65010/11/12/13 PMIC interface header for charger, GPIO, LED, vibrator, and regulator control.
- Important symbols: dense 8-bit register map (`TPS_CHGSTATUS`..`TPS_DEFGPIO`), bit definitions for charger/regulator state, and user-facing mode constants (`LED1/LED2`, `GPIO1..GPIO4`, `ON/OFF/BLINK`, `LOW/HIGH`).
- Dependencies/integration: exposes board glue via `struct tps65010_board` with optional `setup`/`teardown` callbacks over `struct i2c_client` and `struct gpio_chip`; exported `tps65010_*` functions are the shared subdriver API.
- Risks: API uses raw `unsigned` arguments instead of enums; `tps65010_config_vregs1()` writes the full register, so callers must preserve unrelated bits; some bits are variant aliases (`TPS_CHARGE_POR` vs `TPS65013_AUA` on bit 7).
- Study notes: the comments encode the intended electrical meaning, especially VBUS current draw and the packaging of 4 GPIOs plus 2 LED-capable lines.

## `sources/bpf-next/include/linux/mfd/tps6507x.h`
- Purpose: shared register and device-definition header for the TPS6507x PMIC/touchscreen family.
- Important symbols: register map from `TPS6507X_REG_PPATH1` to `TPS6507X_REG_WLED_CTRL2`, ADC input selectors, touchscreen mode selectors, `struct tps6507x_board`, and `struct tps6507x_dev` with pluggable `read_dev`/`write_dev` callbacks.
- Dependencies/integration: this is the bus abstraction for child drivers; the core device struct holds `struct device`, `struct i2c_client`, and a PMIC child pointer.
- Risks: relies on undeclared external types in this header (`struct regulator_init_data`, `struct touchscreen_init_data`, `struct tps6507x_pmic`, etc.), so inclusion order matters; `TPS6507X_CON_CTRL1_*` macros are defined twice with identical values.
- Study notes: the important architectural split is between raw register constants and the callback-based access layer in `tps6507x_dev`.

## `sources/bpf-next/include/linux/mfd/tps65086.h`
- Purpose: compact shared header for TPS65086 family MFD/regulator/IRQ support.
- Important symbols: register list, IRQ mask bits, device ID fields, VID masks, `enum tps65086_irqs`, and `struct tps65086`.
- Dependencies/integration: explicitly regmap-based (`struct regmap *regmap`, `struct regmap_irq_chip_data *irq_data`), with a regulator-configuration pointer for subdrivers.
- Risks: several register names intentionally alias the same address (`PIN_EN_MASK2`/`SWVTT_EN`, `PIN_EN_OVR2`/`GPOCTRL`), so callers must use chip-context-aware names.
- Study notes: `DEVICEID1/2` plus the VID masks are the key decoding points for variant handling.

## `sources/bpf-next/include/linux/mfd/tps65090.h`
- Purpose: core interface for TPS65090 PMIC family, covering IRQ numbering, regulator IDs, platform data, and simple regmap helpers.
- Important symbols: IRQ enum, regulator enum, register addresses, `struct tps65090_regulator_plat_data`, `struct tps65090_platform_data`, and inline accessors (`tps65090_write/read/set_bits/clr_bits`).
- Dependencies/integration: regmap-backed parent state in `struct tps65090`; subdevice drivers are expected to call the inline helpers through `dev_get_drvdata()`.
- Risks: `set_bits`/`clr_bits` take a bit number, not a mask; platform comments constrain some fields to specific regulators but the type system does not enforce that; `num_supplicants` is a typo-prone field name.
- Study notes: this header is small but policy-heavy; most behavior is delegated to subdrivers and platform data.

## `sources/bpf-next/include/linux/mfd/tps65217.h`
- Purpose: shared PMIC definition header for TPS65217, spanning charger, WLED, regulators, sequencing, IRQs, and protected register writes.
- Important symbols: full register map to `TPS65217_REG_SEQ6`, many bitfield masks, regulator IDs/counts, backlight enums/pdata, `struct tps65217_board`, `struct tps65217`, and protected write helpers with `level`.
- Dependencies/integration: built around `struct regmap`, `struct regulator_desc`, `struct irq_domain`, and board-supplied regulator/backlight data.
- Risks: the write helpers require correct protection level selection (`NONE/L1/L2`); macro surface mixes charger, regulator, and sequencing concerns in one namespace; `DEFLDO3/4` bit macros exist without similarly named register constants in this header, so variant mapping must be understood elsewhere.
- Study notes: `strobes`, `irq_mask`, and the desc array show that the core object is reused directly by regulator and IRQ subdrivers.

## `sources/bpf-next/include/linux/mfd/tps65218.h`
- Purpose: TPS65218 PMIC family interface for regulators, interrupts, revision IDs, and protected register updates.
- Important symbols: register map, silicon revision constants, interrupt masks, regulator IDs/counts, `enum tps65218_irqs`, `struct tps65218`, and write/set/clear helper prototypes.
- Dependencies/integration: regmap-based parent object with IRQ data and a `regulator_desc` array for 6 DCDCs, 1 LDO, and 2 load switches.
- Risks: `TPS65218_MAX_REG_ID` stops at `LDO_1` even though the family also exposes LS outputs, so callers must not equate “max regulator ID” with “all controllable outputs”; protected writes require the right level and lock discipline.
- Study notes: this header separates logical regulator counts from enum usage; the LS outputs are present but treated differently from voltage regulators.

## `sources/bpf-next/include/linux/mfd/tps65219.h`
- Purpose: variant-dense shared header for TPS65214, TPS65215, and TPS65219 PMICs.
- Important symbols: chip ID enum, extensive aliased register definitions, regulator ID mappings, many per-variant IRQ enums, and the small shared `struct tps65219`.
- Dependencies/integration: regmap/regulator-facing header used by multiple child drivers; most variant handling is encoded via shared addresses plus variant-specific names.
- Risks: heavy aliasing of addresses and bit names across three chips makes misuse easy; regulator IDs for TPS65214/15 intentionally map onto TPS65219 numbering; the enum tag `pmic_id` is reused elsewhere in this subset (`tps6594.h`), so co-inclusion would be problematic.
- Study notes: the main thing to track is which names are true aliases versus which ones represent variant-only features.

## `sources/bpf-next/include/linux/mfd/tps6586x.h`
- Purpose: shared definitions for TPS6586x family regulators, IRQs, and board/subdevice registration.
- Important symbols: slew-rate constants, version IDs, regulator and interrupt enums, `struct tps6586x_settings`, `struct tps6586x_subdev_info`, `struct tps6586x_platform_data`, and exported register/IRQ helpers.
- Dependencies/integration: classic MFD pattern with platform-supplied subdevice table, GPIO/IRQ bases, and regulator init data.
- Risks: the header has no includes but uses `bool`, `struct device_node`, and `struct regulator_init_data`, so it depends on prior declarations; most helper APIs operate on raw `uint8_t` buffers and integer IDs.
- Study notes: the practical interface is the exported read/write/update/IRQ helpers; the rest is child-device discovery data.

## `sources/bpf-next/include/linux/mfd/tps65910.h`
- Purpose: large shared register/bitfield header for TPS65910 and TPS65911 PMICs, covering RTC, regulators, GPIO, interrupts, sleep control, and board data.
- Important symbols: exhaustive register list, hundreds of `_MASK/_SHIFT` definitions, IRQ numbers for both variants, regulator indices, `struct tps65910_board`, `struct tps65910`, and `tps65910_chip_id()`.
- Dependencies/integration: regmap-backed MFD parent with board/platform data arrays for regulators and GPIO sleep/ext-control policy.
- Risks: very broad namespace with many raw hex masks; variant split happens mid-map, so TPS65910 and TPS65911 register meanings diverge while sharing the same header; fixed-size arrays (`TPS65910_NUM_REGS`, `TPS6591X_MAX_NUM_GPIO`) require callers to match the right chip.
- Study notes: the most useful mental split is RTC/PM core, regulators, interrupt blocks, GPIO blocks, and board-policy structs.

## `sources/bpf-next/include/linux/mfd/tps65912.h`
- Purpose: shared MFD header for TPS65912 with register definitions, IRQ layout, GPIO bitfields, and core init declarations.
- Important symbols: register map through `TPS65912_VERNUM`, IRQ bit definitions across four status registers, GPIO field masks, `enum tps65912_irqs`, `struct tps65912`, `tps65912_regmap_config`, and `tps65912_device_init()`.
- Dependencies/integration: direct regmap integration; the state struct is intentionally minimal and meant to be consumed by child drivers.
- Risks: generic macro names like `GPIO_*`, `THERM_*`, and `DCDCCTRL_*` are easy to collide with other headers if included broadly.
- Study notes: compared with older TPS headers, this one is cleaner: register ABI plus one parent-state struct and two exported entry points.

## `sources/bpf-next/include/linux/mfd/tps6594.h`
- Purpose: very large family header for TPS6594/TPS6593/LP8764/TPS65224/TPS652G1, including paged registers, field macros, IRQ numbers/names, and parent-state definition.
- Important symbols: `TPS6594_REG_TO_PAGE()`, page-specific register constants, extensive chip-specific mask macros, separate IRQ enums for TPS6594 and TPS65224, `struct tps6594`, volatile tables, and `tps6594_device_init()`.
- Dependencies/integration: regmap-backed MFD core with optional CRC protocol support and regmap IRQ integration.
- Risks: variant aliasing is pervasive, and many concepts have both TPS6594 and TPS65224 forms with slightly different masks/bit positions; the enum tag `pmic_id` collides with the one in `tps65219.h`.
- Study notes: understand it in layers: page/register layout, per-block masks, IRQ taxonomy, then parent driver state.

## `sources/bpf-next/include/linux/mfd/tps68470.h`
- Purpose: register and bitfield definitions for the TPS68470 PMIC/clock/GPIO companion used in camera-oriented systems.
- Important symbols: register addresses for PLL/clock/GPIO/regulator control, voltage-value masks, GPIO mode encodings, and helper register macros like `TPS68470_GPIO_CTL_REG_A/B(x)`.
- Dependencies/integration: header-only ABI shared by clock/regulator/GPIO-facing code.
- Risks: no includes despite use of `BIT`/`GENMASK`; enable masks are raw register-field masks with little semantic typing; consumers must know the sequencing rules elsewhere.
- Study notes: the practical parts are the GPIO mode encodings and the per-rail value/control registers.

## `sources/bpf-next/include/linux/mfd/twl.h`
- Purpose: umbrella shared header for TWL4030/TWL5030/TWL6030 family MFD devices, spanning module IDs, I2C accessors, interrupt routing, power-bus scripting, and board data.
- Important symbols: module enums, `twl_i2c_*` helpers, interrupt offsets/masks, `TWL_CLASS_IS()` helpers, power-bus message macros, and many platform-data structs (`gpio`, `madc`, `usb`, `power`, `audio`, regulator features).
- Dependencies/integration: this is the central cross-subsystem contract for TWL MFD children; most child drivers reference this header rather than private register headers.
- Risks: enormous namespace and multi-generation variant mixing; many offsets are only meaningful with a matching module ID; broad inclusion increases collision risk.
- Study notes: the core abstraction is `{module id, relative register}` translated by the TWL core into bus/register accesses.

## `sources/bpf-next/include/linux/mfd/twl4030-audio.h`
- Purpose: TWL4030 audio codec register/bitfield header plus a small exported resource-control API.
- Important symbols: codec register addresses, audio/voice interface format bits, mic bias and analog path enables, headphone/speaker gain/pop-control bits, vibra bits, and `enum twl4030_audio_res`.
- Dependencies/integration: intended for codec/ALSA subdrivers layered on TWL MFD audio access; exported functions manage shared audio resources and MCLK.
- Risks: purely macro-driven ABI with many small overlapping masks; resource sequencing is not encoded in types and must be handled by callers.
- Study notes: the useful grouping is clock/APLL control, input path selection, output path/gain, and vibra support.

## `sources/bpf-next/include/linux/mfd/twl6040.h`
- Purpose: MFD/audio header for TWL6040, combining register definitions with parent state and helper APIs for power and PLL control.
- Important symbols: register map, interrupt/status bits, PLL/mclk selector macros, `struct twl6040`, and helpers like `twl6040_reg_read/write`, `twl6040_power`, `twl6040_set_pll`, and `twl6040_get_sysclk`.
- Dependencies/integration: integrates regulators, clocks, GPIO descriptors, regmap IRQs, and MFD child cells.
- Risks: power and PLL handling are explicitly stateful (`power_count`, `ready`, `pll`, clock rates) and depend on locking; misuse can create sequencing bugs not visible from the prototypes alone.
- Study notes: `struct twl6040` is the real integration surface; the register constants mostly support the codec and accessory subdrivers.

## `sources/bpf-next/include/linux/mfd/ucb1x00.h`
- Purpose: core header for UCB1200/UCB1300-style mixed-signal companion chips with GPIO, ADC, touchscreen, and audio/telecom control.
- Important symbols: register indices, IO and IRQ bitfields, ADC control/data fields, `struct ucb1x00`, `struct ucb1x00_dev`, `struct ucb1x00_driver`, inline MCP-backed register helpers, and exported IO/ADC APIs.
- Dependencies/integration: tightly coupled to the MCP bus abstraction and Linux GPIO framework; also exposes an internal child-driver bus model.
- Risks: comments note that SIB clocking must be enabled before register access, but that precondition is only documentary; IO and IRQ state are shared across multiple locks and cached fields.
- Study notes: the dual personality matters here: one parent device state object and a small registration API for functional subdrivers.

## `sources/bpf-next/include/linux/mfd/upboard-fpga.h`
- Purpose: shared state/register definitions for the UP Board CPLD/FPGA driver.
- Important symbols: fixed register window size, FPGA register enum, FPGA type enum, `struct upboard_fpga_data`, and `struct upboard_fpga` with regmap plus control/data GPIO descriptors.
- Dependencies/integration: parent driver owns a regmap and several GPIO lines used to enable/reset/clear/strobe serial-style access to the device.
- Risks: transport details are implicit in the GPIO members, not expressed by helper APIs here; correctness depends on the selected `regmap_config` in `upboard_fpga_data`.
- Study notes: `firmware_version` and `type` are the obvious feature-dispatch fields for child functionality.

## `sources/bpf-next/include/linux/mfd/viperboard.h`
- Purpose: USB transport/header definitions for the Viperboard multi-function device.
- Important symbols: USB endpoint IDs, I2C frequency and command constants, vendor request numbers, packed request/response structs for I2C traffic, and top-level `struct vprbrd`.
- Dependencies/integration: depends on USB core and exposes a `platform_device` inside the parent object for child registration.
- Risks: protocol structs are packed and size-sensitive; several fields are labeled `unknown`, which signals partially reverse-engineered or opaque firmware behavior; one shared buffer is reused under a mutex for all traffic.
- Study notes: the transport is USB-first, with I2C tunneled over vendor control/bulk messages rather than native bus objects.

## `sources/bpf-next/include/linux/mfd/wcd934x/registers.h`
- Purpose: hardware ABI header for Qualcomm WCD934x codecs, covering register addresses, bitfields, IRQ numbering, and Slimbus port/window definitions.
- Important symbols: absolute register constants across analog, digital, RX/TX path, clock/reset, boost, mux, MBHC, IRQ, and Slimbus blocks; helper macros for indexed registers and masks; `WCD934X_NUM_IRQS`.
- Dependencies/integration: no includes here, but it assumes `BIT`/`GENMASK`; it is meant to be consumed by the WCD934x family driver and codec subcomponents.
- Risks: visible duplicate macro definitions and some reused/inconsistent addresses make this a fragile macro surface; the file is large enough that accidental use of the wrong block’s mask is easy.
- Study notes: split it mentally into top-level power/clock, analog/MBHC, codec TX/RX pipelines, and Slimbus transport registers.

## `sources/bpf-next/include/linux/mfd/wcd934x/wcd934x.h`
- Purpose: minimal parent-state header for the WCD934x family.
- Important symbols: `WCD934X_MAX_SUPPLY` and `struct wcd934x_ddata` with bulk regulators, regmap IRQ data, regmap, external clock, device pointer, and IRQ.
- Dependencies/integration: couples regulator, clock, regmap, and Slimbus-facing code around a single shared state object.
- Risks: supply count is fixed at 5 here; actual supply naming/order must match elsewhere because the struct only stores bulk data slots.
- Study notes: this file is intentionally thin; pair it with `registers.h` to understand both state and register ABI.

## `sources/bpf-next/include/linux/mfd/wm831x/auxadc.h`
- Purpose: WM831x auxiliary ADC/comparator register definitions plus public ADC read APIs.
- Important symbols: AUXADC data/control/source bitfields, comparator bitfields, calibration constants, `enum wm831x_auxadc`, and `wm831x_auxadc_read()` / `_read_uv()`.
- Dependencies/integration: depends on opaque `struct wm831x`; used by the WM831x core and any client wanting raw or microvolt-converted measurements.
- Risks: most register fields are raw 12-bit values; conversion correctness depends on calibration and source selection; comparator threshold programming is exposed as plain masks.
- Study notes: the enum values line up with source-select bits, making the ADC source mapping easy to follow.

## `sources/bpf-next/include/linux/mfd/wm831x/core.h`
- Purpose: main WM831x MFD core interface, register map, chip typing, IRQ/AUXADC/core APIs, and parent-device state.
- Important symbols: huge register list, common bitfield macros, `enum wm831x_parent`, `struct wm831x`, device I/O helpers, device/IRQ lifecycle functions, `wm831x_irq()`, `wm831x_regmap_config`, and OF match table export.
- Dependencies/integration: integrates regmap, irqdomain, OF, platform data, AUXADC, and internal security-key locking around sensitive registers.
- Risks: writable access to protected registers requires unlock/lock discipline; the parent struct exposes many mutable caches and flags that subdrivers should not manipulate directly; multiple internal mutexes imply nontrivial concurrency rules.
- Study notes: `struct wm831x` is the key artifact; it centralizes IRQ mask caching, GPIO update staging, AUXADC arbitration, and security-key state.

## `sources/bpf-next/include/linux/mfd/wm831x/gpio.h`
- Purpose: WM831x GPIO control register field definitions.
- Important symbols: `WM831X_GPN_*` masks/shifts and pre-shifted pull-mode constants (`NONE`, `DOWN`, `UP`).
- Dependencies/integration: narrow companion header for GPIO/pinctrl-like WM831x code using the `GPIOx_CONTROL` registers defined in the core header.
- Risks: bit 7 is dual-named (`GPN_ENA` and `GPN_TRI`) to reflect context-dependent meaning, so callers must apply the right interpretation for the configured mode/variant.
- Study notes: this file is intentionally small; it exists to avoid duplicating GPIO field encodings across WM831x drivers.
