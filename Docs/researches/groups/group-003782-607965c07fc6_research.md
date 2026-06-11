## `sources/bpf-next/include/linux/mfd/wm831x/irq.h`
- Purpose: register/bitfield map for the WM831x interrupt controller plus Linux-visible IRQ numbering for subevents exposed by the MFD.
- Important symbols: `WM831X_IRQ_*` enumerates 58 logical IRQs (`WM831X_NUM_IRQS`), spanning thermal, GPIO1-16, ON pin, power-path/PPM, watchdog, RTC, charger, touch, AUXADC/comparators, current sinks, high-current DCDC faults, and undervoltage events.
- Important configuration: register groups are split into top-level interrupt summary bits (`System Interrupts`, `R16400`) and per-bank status/mask registers (`R16401`-`R16405`, masks at `R16408`-`R16413`); `R16407` exposes IRQ pin mode with `WM831X_IRQ_OD` and `WM831X_IM_IRQ`.
- Dependencies/integration: intended for core IRQ-chip code and child WM831x function drivers that need stable logical IRQ IDs and exact register masks for ack/mask/unmask flows.
- Risks: numbering has a gap (`WM831X_IRQ_CHG_OV` = 27, next visible logical IRQ is `WM831X_IRQ_CHG_END` = 29), so consumers must not assume dense status-bank ordering; many names differ only by prefix (`*_INT`, `*_EINT`, `IM_*`), which is easy to misuse in mask vs status code.
- Study notes: understand this as a two-level IRQ hierarchy: summary bits indicate a bank/source class, then bank-specific `*_EINT` bits identify the leaf interrupt; the header is purely declarative and does not define dispatch policy.

## `sources/bpf-next/include/linux/mfd/wm831x/otp.h`
- Purpose: public OTP/fuse interface declarations and register-field definitions for WM831x unique ID and factory/customer OTP regions.
- Important symbols: lifecycle hooks `wm831x_otp_init()` and `wm831x_otp_exit()`; eight consecutive unique-ID register fields; factory/customer OTP ID fields such as `WM831X_OTP_FACT_FINAL`, `WM831X_OTP_CUST_FINAL`, and `WM831X_OTP_AUTO_PROG`.
- Important configuration: factory OTP registers encode analogue trims (`DC1/2/3_TRIM`, `OSC_TRIM`, `BG_TRIM`, `LPBG_TRIM`), child I2C address data, charge trim, and chip ID; `DBE CHECK DATA` exposes a validity/data field for OTP verification.
- Dependencies/integration: depends on a forward-declared `struct wm831x`; likely consumed by the WM831x core and any code needing silicon identity, trim data, or OTP programming state.
- Risks: the repeated macro names `WM831X_UNIQUE_ID_MASK/SHIFT/WIDTH` are reused for multiple registers, so the header only preserves field geometry, not register identity; code must pair these macros with the correct register address externally.
- Study notes: this file is mostly about fuse layout rather than access mechanics; the presence of `*_FINAL` and `OTP_AUTO_PROG` suggests one-way programming state is important, but actual write sequencing is not visible here.

## `sources/bpf-next/include/linux/mfd/wm831x/pdata.h`
- Purpose: platform-data contract for configuring WM831x subdevices before widespread DT-based probing.
- Important symbols: per-function pdata structs for backlight, backup charger, main battery charger, BuckV DVS, status LEDs, touchscreen, and watchdog; `enum wm831x_status_src` and `enum wm831x_watchdog_action` encode hardware policy choices.
- Important configuration: `struct wm831x_pdata` aggregates board-wide settings such as `pre_init`/`post_init` callbacks, `irq_cmos`, `disable_touch`, `soft_shutdown`, IRQ/GPIO base offsets, GPIO defaults, and regulator init-data arrays sized by `WM831X_MAX_*` constants.
- Dependencies/integration: references forward-declared `struct wm831x` and `struct regulator_init_data`; this is the glue between the MFD core and board code describing child devices and default regulator wiring.
- Risks: many fields are plain `int` with unit-sensitive comments (`mV`, `uA`, `mA`, minutes), so unit mistakes are easy; array indexing is positional (`LED1 = 0`, `DCDC1 = 0`, etc.), which couples board code tightly to internal numbering.
- Study notes: `WM831X_GPIO_CONFIGURE` appears to be a sentinel/config flag layered on top of `gpio_defaults[]`; BuckV pdata is specifically about hardware DVS handoff and GPIO-based state observation, not generic regulator configuration.

## `sources/bpf-next/include/linux/mfd/wm831x/pmu.h`
- Purpose: bitfield definitions for WM831x PMU-facing power-state, charger, backup charger, and system-status registers.
- Important symbols: power-state bits like `WM831X_CHIP_ON`, `WM831X_CHIP_SLP`, `WM831X_USB_ILIM`; charger control/status fields including `WM831X_CHG_ENA`, `WM831X_CHG_ITERM`, `WM831X_CHG_VSEL`, `WM831X_CHG_STATE_MASK`; backup charger controls such as `WM831X_BKUP_CHG_ENA` and `WM831X_BKUP_CHG_ILIM_MASK`.
- Important configuration: charger status has named encoded states (`OFF`, `TRICKLE`, `FAST`, overtemperature variants, `DEFECTIVE`) using `WM831X_CHG_STATE_SHIFT`; system status exposes source presence bits (`PWR_WALL`, `PWR_USB`, `PWR_SRC_BATT`) and thermal warning state.
- Dependencies/integration: intended for battery, charger, power-supply, and system power-management code layered on the WM831x core register API.
- Risks: several fields are encoded bit ranges rather than one-hot flags, so direct equality tests must mask and shift properly; charger-related pdata in `pdata.h` likely maps onto these fields, but no conversion tables are visible here.
- Study notes: this header separates control registers from observable status cleanly, making it useful to trace policy vs telemetry paths when reading charger/PMU driver code.

## `sources/bpf-next/include/linux/mfd/wm831x/regulator.h`
- Purpose: extensive register-field definitions for WM831x regulators and current sinks, covering enable, status, fault, DVS, ON/SLEEP slots, and power-good sources.
- Important symbols: current sink controls (`WM831X_CS1_*`, `WM831X_CS2_*`), global enable/status registers for DCDC/EPE/LDO blocks, undervoltage/high-current status bits, per-regulator control blocks for `DC1`-`DC4` and `LDO1`-`LDO11`, plus `WM831X_ISINK_MAX_ISEL` and exported table `wm831x_isinkv_values[]`.
- Important configuration: regulators use consistent patterns for hardware control source (`*_HWC_SRC`), hardware mode/voltage select, ON/SLEEP slot assignment, ON/SLEEP voltage, and DVS source/value; visible power-good registers (`R16526`/`R16527`) expose readiness signals per rail.
- Dependencies/integration: primary ABI surface for WM831x regulator drivers and possibly LED/current-sink consumers; the exported `wm831x_isinkv_values[]` suggests runtime lookup of current sink settings to physical values.
- Risks: the header is mechanically repetitive and easy to misuse due to near-identical macros across rails; visible scope mixes multiple regulator classes with different field widths (`7-bit` DCDC VSEL, `5-bit` many LDOs, `4-bit` LDO11), so generic code must branch carefully by rail type.
- Study notes: visible DC1/DC2 blocks support richer DVS and high-current configuration than later LDO sections; if tracing runtime sequencing, start with enable/status registers, then per-rail ON/SLEEP config, then fault/status banks.

## `sources/bpf-next/include/linux/mfd/wm831x/status.h`
- Purpose: compact register-field map for WM831x status LED programming.
- Important symbols: `WM831X_LED_SRC_*`, `WM831X_LED_MODE_*`, `WM831X_LED_SEQ_LEN_*`, `WM831X_LED_DUR_*`, and `WM831X_LED_DUTY_CYC_*` masks/shifts/widths.
- Important configuration: a single visible register layout packs source selection, mode, sequence length, duration, and duty cycle into one 16-bit control word.
- Dependencies/integration: complements `wm831x_status_pdata` in `pdata.h`; status LED drivers would combine pdata policy with these bit encodings when writing the hardware register.
- Risks: there are no symbolic enumerants for actual field values here, only masks/shifts, so meaning of encoded values lives elsewhere; misuse is easy without datasheet or driver-side translation tables.
- Study notes: this header is intentionally minimal and purely declarative; useful mainly as the low-level write target for LED policy set elsewhere.

## `sources/bpf-next/include/linux/mfd/wm831x/watchdog.h`
- Purpose: watchdog register bit definitions for WM831x.
- Important symbols: enable/debug/reset/sleep bits (`WM831X_WDOG_ENA`, `WM831X_WDOG_DEBUG`, `WM831X_WDOG_RST_SRC`, `WM831X_WDOG_SLPENA`, `WM831X_WDOG_RESET`) and encoded fields for secondary action, primary action, and timeout (`WM831X_WDOG_SECACT_MASK`, `WM831X_WDOG_PRIMACT_MASK`, `WM831X_WDOG_TO_MASK`).
- Important configuration: the single visible watchdog register (`R16388`) packs both policy and control, matching the higher-level watchdog pdata enum in `pdata.h`.
- Dependencies/integration: consumed by the watchdog driver and by board-level configuration that selects interrupt/reset/wake semantics.
- Risks: `WM831X_WDOG_RESET` is a control bit distinct from action fields, so code must distinguish immediate reset requests from timeout behavior programming; no symbolic timeout/action enumerants are provided here.
- Study notes: when pairing with `wm831x_watchdog_pdata`, the mapping from enum values to `PRIMACT`/`SECACT` bit patterns must be supplied in implementation code, not this header.

## `sources/bpf-next/include/linux/mfd/wm8350/audio.h`
- Purpose: audio/codec register map, bit definitions, IRQ IDs, clock-divider enums, and platform-data structs for the WM8350 PMIC audio block.
- Important symbols: register addresses for clocking, FLL, DAC/ADC, mixers, outputs, AIF, and jack detect; field macros for clock selection/division, volume/update bits, mixer routing, audio interface formatting, and jack status; platform structs `wm8350_audio_platform_data` and `wm8350_codec`.
- Important configuration: exposes a full codec bring-up surface including VMID/current tuning, FLL source/dividers, ADC/DAC clocking, LRCLK/BCLK formatting, mixer topology, anti-pop behavior, and audio-related IRQs (`WM8350_IRQ_CODEC_*`).
- Dependencies/integration: includes `<linux/platform_device.h>` and is pulled into `wm8350/core.h`; platform data is board-specific and affects analogue startup/shutdown sequencing and bias behavior.
- Risks: the header contains duplicate macro names like `WM8350_DAC_VU`, `WM8350_ADC_VU`, `WM8350_IN_VU`, `WM8350_OUT1_VU` reused across registers, which is convenient but loses register locality; many field values are pre-shifted while others are raw enums, so call sites must know which form each macro uses.
- Study notes: this file mixes low-level codec register ABI with board tuning policy; for code reading, separate clock/AIF setup, analogue path power-up, and mixer routing as three distinct concerns.

## `sources/bpf-next/include/linux/mfd/wm8350/comparator.h`
- Purpose: AUXADC/comparator register map and public readback API for the WM8350.
- Important symbols: ADC control/readback registers, generic comparator control/threshold registers, IRQ IDs for data-ready and comparator events, channel IDs (`WM8350_AUXADC_*`), and `wm8350_read_auxadc()`.
- Important configuration: ADC conversion behavior is controlled through polling, calibration, wait, and mask mode fields; readback words include scale/reference flags plus 12-bit data; comparator registers choose source, polarity (`*_GT`), and threshold.
- Dependencies/integration: forward-declares `struct wm8350`; likely used by hwmon, charger/power logic, and any subsystem needing voltages or temperature from the PMIC’s ADC.
- Risks: conversion units differ by source, and only one coefficient constant (`WM8350_AUX_COEFF`) is exposed for USB/LINE/BATT scaling; callers must not assume all channels share the same physical conversion.
- Study notes: the API suggests synchronous read access layered over core/IRQ machinery in `wm8350/core.h`; comparator functionality is split from general GPIO/IRQ handling even though events feed the shared interrupt controller.

## `sources/bpf-next/include/linux/mfd/wm8350/core.h`
- Purpose: central WM8350 MFD/core header defining register space, common device structure, interrupt helpers, platform data, and low-level IO APIs.
- Important symbols: global register IDs (`WM8350_*`), top-level interrupt/status/mask bits, chip revision IDs, `WM8350_NUM_IRQ`, `WM8350_NUM_IRQ_REGS`, exported `wm8350_regmap`, core state struct `struct wm8350`, and init/IO/IRQ function prototypes.
- Important configuration: `struct wm8350` owns regmap access state, IRQ mask state, auxadc synchronization primitives, and embedded child-function state (`codec`, `gpio`, `hwmon`, `pmic`, `power`, `rtc`, `wdt`); `struct wm8350_platform_data` provides board init callback and IRQ/GPIO numbering.
- Dependencies/integration: includes kernel primitives and child WM8350 headers (`audio.h`, `gpio.h`, `pmic.h`, `rtc.h`, `supply.h`, `wdt.h`), making it the main integration point for the whole WM8350 family.
- Risks: static inline IRQ helpers assume `irq_base` is populated and use `request_threaded_irq()` with `IRQF_ONESHOT`; users must register WM8350 child IRQs relative to the PMIC’s internal numbering, not Linux global IRQs. Lock/unlock state (`unlocked`) implies some registers are write-protected, but policy is not visible here.
- Study notes: this is the architectural anchor for WM8350 research. Read it first to understand ownership, then descend into child headers for subsystem-specific register maps and APIs.

## `sources/bpf-next/include/linux/mfd/wm8350/gpio.h`
- Purpose: GPIO register map, function multiplexing definitions, configuration API, and GPIO-child state for WM8350.
- Important symbols: GPIO register addresses, per-pin alternate function constants for GPIO0-12, generic config enums (`DIR`, active level, pull, invert, debounce), register bit masks for debounce/pull/intmode/direction/function/status, API `wm8350_gpio_config()`, and logical IRQ macro `WM8350_IRQ_GPIO(x)`.
- Important configuration: each pin has a constrained mux table mixing GPIO with PMIC-specific roles like `PWR_ON`, `LDO_EN`, `32KHZ`, `RTC_OUT`, `MICDET`, `OPCLK_OUT`, `ALTSCL`, and `ALTSDA`; register layout is mostly one bit per GPIO, with mux fields packed 4 per register.
- Dependencies/integration: includes `<linux/platform_device.h>`, forward-declares `struct wm8350`, and is embedded in `struct wm8350` via `struct wm8350_gpio`.
- Risks: alternate function definitions are pin-specific and numerically overloaded, so a function value valid on one GPIO is not portable to another; naming like `CFG` in polarity/type register is terse and implementation-dependent.
- Study notes: `WM8350_IRQ_GPIO(x)` maps GPIO interrupts onto the PMIC internal IRQ namespace starting at 50, which matches the high end of the IRQ numbering defined in `core.h`.

## `sources/bpf-next/include/linux/mfd/wm8350/pmic.h`
- Purpose: WM8350 PMIC/regulator/current-sink register map plus helper APIs and platform-facing state for regulators and LED/current-sink integration.
- Important symbols: regulator/current-sink register IDs, bitfields for DCDC/LDO/limit-switch/current-sink control, regulator numbering constants (`WM8350_DCDC_*`, `WM8350_LDO_*`, `WM8350_ISINK_*`), hibernate mode constants, regulator IRQ IDs, and APIs such as `wm8350_register_regulator()`, `wm8350_register_led()`, `wm8350_dcdc_set_slot()`, `wm8350_ldo_set_slot()`, `wm8350_isink_set_flash()`.
- Important configuration: covers requested/active/sleep regulator state, startup/shutdown slot timing, UV error action, hibernate behavior, voltage select, force-PWM controls, current-sink flash timing, and LED helper structs that bind an ISINK and DCDC regulator pair to `led_classdev`.
- Dependencies/integration: includes `<linux/platform_device.h>`, `<linux/leds.h>`, and `<linux/regulator/machine.h>`; `struct wm8350_pmic` is embedded into `struct wm8350` by `core.h`.
- Risks: this header mixes several abstraction layers: raw register fields, regulator IDs, LED composition, and helper APIs. Many constants are pre-shifted policy values, so combining them incorrectly with raw masks is easy. `NUM_WM8350_REGULATORS` fixes array sizes and couples code to the visible device variant.
- Study notes: DCDC2/5 are modeled differently from DCDC1/3/4/6 because they expose mode/feedback/ILIM fields directly. The LED path is built on regulators rather than a separate LED engine, which is useful context when tracing current-sink users.

## `sources/bpf-next/include/linux/mfd/wm8350/rtc.h`
- Purpose: RTC/alarm register map, bit definitions, encoded values, IRQ IDs, and child state for WM8350 RTC support.
- Important symbols: RTC/alarm register addresses, masks/shifts for seconds/minutes/hours/day/date/month/year, time-control flags (`WM8350_RTC_BCD`, `WM8350_RTC_12HR`, `WM8350_RTC_SET`, `WM8350_RTC_ALMSET`, periodic/tick fields), tick-control bits, IRQ IDs (`WM8350_IRQ_RTC_PER`, `SEC`, `ALM`), and `struct wm8350_rtc`.
- Important configuration: supports BCD vs binary mode, 12h vs 24h, DST, separate set/run bits for clock and alarm, periodic interrupt selection, and digital square-wave output frequency.
- Dependencies/integration: includes `<linux/platform_device.h>` and uses `struct rtc_device *` inside `struct wm8350_rtc`; the child struct is embedded in the WM8350 core state.
- Risks: several “don’t care” alarm values are expressed as `-1`, which is a software convention, not a hardware bit pattern; code must translate that sentinel explicitly. Month/day constants are provided both as ordinal values and BCD values, so the selected time mode matters.
- Study notes: this header exposes a richer RTC control model than just timekeeping; the `RTC_SET`/`ALMSET` and status bits are worth checking first when debugging suspend/resume or alarm programming behavior.
