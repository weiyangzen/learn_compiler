## `sources/bpf-next/drivers/leds/Kconfig`
- Purpose: top-level feature map for the LED subsystem. It gates the core (`NEW_LEDS`, `LEDS_CLASS`, flash and multicolor classes), test coverage (`LEDS_KUNIT_TEST`), generic helpers (`LEDS_GPIO_REGISTER`, `LEDS_EXPRESSWIRE`), and a large catalog of platform/device drivers.
- Important symbols/configuration: `NEW_LEDS` is the master menu; most drivers depend on `LEDS_CLASS`, while flash and RGB stacks additionally depend on `LEDS_CLASS_FLASH` or `LEDS_CLASS_MULTICOLOR`. Several options force built-in semantics (`LEDS_GPIO_REGISTER`, `LEDS_COBALT_RAQ`, `LEDS_SYSCON`) because exported helpers or arch integration cannot be modular.
- Dependencies/integration: many entries bind LED support to specific buses (`I2C`, `SPI`, `PWM`), MFD parents, DT (`OF`), GPIO, or architecture symbols. The file also pulls in submenus via `source "drivers/leds/blink/Kconfig"`, `flash/Kconfig`, `rgb/Kconfig`, `trigger/Kconfig`, and `simatic/Kconfig`.
- Risks/study notes: this file defines composition rules more than behavior; notable for cross-subsystem glue such as `LEDS_EXPRESSWIRE` being intentionally independent of `NEW_LEDS`, and for policies like `select LEDS_TRIGGERS` that silently expand runtime behavior. There is also a naming mismatch visible here vs the main Makefile: Kconfig declares `LEDS_OSRAM_AMS_AS3668`, while the Makefile uses `CONFIG_LEDS_AS3668`.

## `sources/bpf-next/drivers/leds/Makefile`
- Purpose: build manifest for the LED subsystem, mapping `CONFIG_*` symbols to core objects, platform drivers, helper libraries, and subdirectories.
- Important symbols/configuration: core objects are split cleanly (`led-core.o`, `led-class*.o`, `led-triggers.o`, `led-test.o`); flash, RGB, trigger, blink, and simatic are delegated to subdirectories. `LEDS_EXPRESSWIRE` builds as an always-separate helper library.
- Dependencies/integration: Kconfig decisions resolve here into final object inclusion. `obj-$(CONFIG_LEDS_CLASS_FLASH) += flash/` and `obj-$(CONFIG_LEDS_CLASS_MULTICOLOR) += rgb/` are the main integration edges from feature class to driver families.
- Risks/study notes: the file is intended to stay sorted. Visible integration risk: `obj-$(CONFIG_LEDS_AS3668) += leds-as3668.o` does not match the visible Kconfig symbol name `LEDS_OSRAM_AMS_AS3668`, which would prevent that object from building unless another symbol exists elsewhere.

## `sources/bpf-next/drivers/leds/blink/Kconfig`
- Purpose: declares blink-controller-specific drivers that live under `drivers/leds/blink/`.
- Important symbols/configuration: `LEDS_BCM63138` enables a Broadcom SoC LED controller with DT/MMIO dependencies and defaults on `ARCH_BCMBCA`; `LEDS_LGM` enables Intel Lightning Mountain SSO LEDs/GPIO with `GPIOLIB`, `MFD_SYSCON`, DT, and x86 or `COMPILE_TEST`.
- Dependencies/integration: both depend on `LEDS_CLASS`, so they expose standard LED class devices while relying on SoC-specific hardware blinking.
- Risks/study notes: the LGM entry is not consistently tab-indented like most Kconfig content, which is cosmetic but unusual in kernel style. Functional behavior is mostly in the paired C drivers.

## `sources/bpf-next/drivers/leds/blink/Makefile`
- Purpose: build map for blink-controller drivers.
- Important symbols/configuration: `CONFIG_LEDS_BCM63138` builds `leds-bcm63138.o`; `CONFIG_LEDS_LGM` builds `leds-lgm-sso.o`.
- Dependencies/integration: this is the concrete bridge from `blink/Kconfig` to compiled driver objects.
- Risks/study notes: minimal file; useful mainly for confirming symbol-to-object mapping during code trace.

## `sources/bpf-next/drivers/leds/blink/leds-bcm63138.c`
- Purpose: MMIO platform driver for the Broadcom BCM63138-family LED controller, exposing per-pin LED class devices with hardware blink support.
- Important symbols/configuration: `struct bcm63138_leds` owns the register base and spinlock; `struct bcm63138_led` holds per-LED metadata. Key registers are `BCM63138_*_CTRL`, polarity registers, `SW_DATA`, and the per-bank flash/brightness registers. Brightness is capped at `BCM63138_MAX_BRIGHTNESS = 9`.
- Dependencies/integration: DT-compatible `"brcm,bcm63138-leds"`; child nodes provide `reg` and optional `active-low`. LEDs register through `devm_led_classdev_register_ext()`, use pinctrl default states, and rely on the generic LED class callbacks `brightness_set` and `blink_set`.
- Risks/study notes: blinking only supports a small discrete set of equal on/off delays; unsupported periods return `-EINVAL`. Initialization writes controller-global polarity/state registers and disables HW LED ownership, so the driver assumes exclusive control. No explicit duplicate-pin detection across child nodes is visible. Register field math uses `fls(BCM63138_LEDS_PER_REG - 1)` to derive the bank index; that works for 8 LEDs/register but is worth checking if the hardware model ever changes.

## `sources/bpf-next/drivers/leds/blink/leds-lgm-sso.c`
- Purpose: combined LED/GPIO driver for Intel Lightning Mountain SSO hardware, supporting software-driven outputs, hardware blink, and optional hardware-triggered LEDs.
- Important symbols/configuration: `struct sso_led_priv` owns the shared regmap, clocks, frequency tables, GPIO chip, and LED list. `struct sso_led_desc` captures per-node DT policy such as `hw_blink`, `hw_trig`, default trigger, retain-state flags, and blink rate. Core register handling centers on `SSO_CON0..3`, `SSO_CPU`, blink tables, and per-pin `DUTY_CYCLE()`.
- Dependencies/integration: DT-compatible `"intel,lgm-ssoled"`; regmap comes from `syscon_node_to_regmap()`. The driver both registers LED class devices and exposes a `gpio_chip`, so unused SSO pins can act as GPIO outputs. LED nodes are read from a named child container `ssoled`.
- Risks/study notes: the implementation mixes GPIO and LED ownership with a software allocation bitmap, so overlapping DT/GPIO usage is a key study point. The driver manually calls `regmap_exit()` on a syscon-derived regmap, which is atypical because syscon regmaps are shared objects rather than private allocations. `sso_led_pin_blink_off()` looks non-obvious for group 0 and merits close hardware-spec comparison. Frequency selection rounds aggressively to supported bins and can silently clamp to the highest entry.

## `sources/bpf-next/drivers/leds/flash/Kconfig`
- Purpose: configuration menu for flash/torch LED drivers, only visible when `LEDS_CLASS_FLASH` is enabled.
- Important symbols/configuration: it covers GPIO-only parts (`LEDS_AAT1290`, `LEDS_RT8515`, `LEDS_SGM3140`), I2C/regmap devices (`LEDS_AS3645A`, `LEDS_LM3601X`, `LEDS_RT4505`, `LEDS_SY7802`, `LEDS_TPS6131X`), PMIC/MFD-backed drivers (`LEDS_MAX77693`, `LEDS_MT6360`, `LEDS_MT6370_FLASH`, `LEDS_QCOM_FLASH`), and ExpressWire-based `LEDS_KTD2692`.
- Dependencies/integration: several entries optionally integrate with V4L2 flash via the permissive pattern `depends on V4L2_FLASH_LED_CLASS || !V4L2_FLASH_LED_CLASS`, meaning the driver works with or without the media-side helper enabled.
- Risks/study notes: this menu is a useful index of transport type and subsystem coupling. `LEDS_KTD2692` is the only visible user of `LEDS_EXPRESSWIRE` in this subset.

## `sources/bpf-next/drivers/leds/flash/Makefile`
- Purpose: build manifest for flash/torch LED drivers.
- Important symbols/configuration: maps each `CONFIG_LEDS_*` flash option to its object, e.g. `leds-aat1290.o`, `leds-as3645a.o`, `leds-qcom-flash.o`.
- Dependencies/integration: selected indirectly from the top-level LED Makefile when `CONFIG_LEDS_CLASS_FLASH` enables the `flash/` subdirectory.
- Risks/study notes: no behavior here; useful for confirming file coverage and symbol names.

## `sources/bpf-next/drivers/leds/flash/leds-aat1290.c`
- Purpose: GPIO-bitbanged flash/torch driver for the Skyworks AAT1290, exposing LED flash class plus optional V4L2 flash controls.
- Important symbols/configuration: `aat1290_as2cwire_write()` implements the device’s pulse protocol on `gpio_en_set` and `gpio_fl_en`. `struct aat1290_led_config_data` derives max torch current, flash current, timeout, external strobe capability, and max brightness. The driver uses a non-linear `mm_current_scale[]` for movie-mode brightness mapping.
- Dependencies/integration: platform driver matched by `"skyworks,aat1290"`; DT child must provide `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`. It registers a `led_classdev_flash` and optionally a `v4l2_flash` subdevice, with pinctrl-based host/ISP switching for external strobe.
- Risks/study notes: writing the flash safety timer can spuriously turn torch mode on, so timeout updates are deferred until actual strobe; that hardware quirk drives much of the callback design. The driver resets `brightness` and `movie_mode` after flash events because the part loses that state. It manually frees `mm_current_scale` when V4L2 is disabled, which makes the conditional lifetime handling worth tracing.

## `sources/bpf-next/drivers/leds/flash/leds-as3645a.c`
- Purpose: I2C flash-controller driver for AS3645A/LM3555-class hardware, exposing both a flash/assist LED and a separate indicator LED, plus V4L2 integration for both.
- Important symbols/configuration: register access is raw SMBus (`as3645a_read/write`). `struct as3645a` caches mode, timeout, flash/assist/indicator currents, DT nodes, and strobe source. Key setup helpers are `as3645a_set_current()`, `as3645a_set_timeout()`, `as3645a_set_control()`, and `as3645a_detect()`.
- Dependencies/integration: requires firmware child nodes with `reg = 0` for flash and `reg = 1` for indicator. It registers one `led_classdev_flash`, one plain `led_classdev`, and corresponding V4L2 flash/indicator devices.
- Risks/study notes: the file defines `struct mutex mutex` but none of the operational callbacks visibly lock it; concurrency is therefore largely unmanaged despite hardware state being shared across LED modes. `lm3555` support is implied by comments but not by separate ID matching here. The `as3645a_current_to_reg()` helper’s `is_flash` branch names look inverted relative to the min/max constants it uses, so that path deserves careful validation.

## `sources/bpf-next/drivers/leds/flash/leds-ktd2692.c`
- Purpose: ExpressWire-based flash/torch driver for Kinetic KTD2692 using a control GPIO plus optional auxiliary enable GPIO and regulator.
- Important symbols/configuration: `struct ktd2692_context` embeds `expresswire_common_props`, a `led_classdev_flash`, mutex, regulator, aux GPIO, and cached mode. `ktd2692_timing` defines the pulse timings consumed by `expresswire_write_u8()`. Mode registers are synthesized by OR-ing command bases such as `KTD2692_REG_MOVIE_CURRENT_BASE` and `KTD2692_REG_MODE_BASE`.
- Dependencies/integration: DT-compatible `"kinetic,ktd2692"`; depends on the shared ExpressWire helper API (`MODULE_IMPORT_NS("EXPRESSWIRE")`). Child DT supplies current/timeout limits; driver registers only a flash-class LED, no V4L2 device.
- Risks/study notes: flash timeout programming happens only in `strobe_set`; `timeout_set()` is intentionally a no-op because the framework caches the value. Like several simple flash drivers, the strobe path forces the class brightness back to off afterward. The driver assumes a single child LED node and stores the LED name directly from DT label/name.

## `sources/bpf-next/drivers/leds/flash/leds-lm3601x.c`
- Purpose: regmap/I2C flash driver for TI LM36010/LM36011 family, handling torch/IR mode plus flash strobe and fault reporting.
- Important symbols/configuration: `struct lm3601x_led` stores register map, timeout cache, fault cache, current limits, and `led_mode` distinguishing IR vs torch. Core ops are `lm3601x_brightness_set()`, `lm3601x_strobe_set()`, `_flash_brightness_set`, `timeout_set`, and `fault_get`.
- Dependencies/integration: DT child node selects LED mode via `reg` (`LM3601X_LED_IR` or `LM3601X_LED_TORCH`) and provides max torch/flash current and timeout. The driver registers a single `led_classdev_flash`; no V4L2 sidecar is present here.
- Risks/study notes: `lm3601x_parse_node()` assigns `*fwnode = child` and then unconditionally drops the handle with `fwnode_handle_put(child)` before returning, so the caller may receive a released handle. `strobe_set()` compares a microsecond timeout cache against the raw `LM3601X_CFG_REG` register value before deciding to update, which mixes units and likely makes the comparison ineffective. Fault reads clear hardware flags, so polling order matters.

## `sources/bpf-next/drivers/leds/flash/leds-max77693.c`
- Purpose: flash-cell driver for the MAX77693 MFD, supporting one or two flash outputs, optional current sharing across both channels, LED flash class registration, and V4L2 external strobe control.
- Important symbols/configuration: `struct max77693_led_device` centralizes shared regmap state, current caps, mode flags, timeout cache, and joint-output policy. `struct max77693_sub_led` carries per-output classdev/V4L2 state. Core helpers include `max77693_set_mode_reg()`, `max77693_add_mode()/clear_mode()`, current distribution helpers, and DT parsing of `led-sources`.
- Dependencies/integration: platform child of the MAX77693 MFD; uses parent regmap and private register definitions from MAX77693 headers. Each LED child binds to one or both hardware outputs through `led-sources`, then registers as a flash-class device plus optional `v4l2_flash`.
- Risks/study notes: this file has the richest shared-state logic in the subset. Joint-output mode changes allowed modes and current distribution semantics substantially, so any bug there affects both channels. DT parsing permits one logical LED spanning both outputs. Fault reporting is cached on strobe rather than recomputed on every query.

## `sources/bpf-next/drivers/leds/flash/leds-mt6360.c`
- Purpose: Mediatek MT6360 LED driver covering plain current-sink LEDs, multicolor RGB composition, and dual flash LEDs with LED flash class and V4L2 support.
- Important symbols/configuration: `struct mt6360_priv` owns the shared regmap, mutex, usage bitmaps, and flexible array of `struct mt6360_led`. The union inside `struct mt6360_led` lets one object act as plain LED, multicolor LED, or flash LED. Flash control uses `fled_strobe_used` and `fled_torch_used` to serialize access to the shared flash engine.
- Dependencies/integration: platform child of an MFD/PMIC exposing regmap. Child fwnodes determine mode via `color` and `reg`; RGB and multicolor nodes can aggregate ISNK1-3 into a virtual multicolor LED. Flash nodes register both LED flash class and V4L2 flash devices.
- Risks/study notes: one hardware flash engine serves both flash channels, so concurrent torch/strobe is rejected in software. `_mt6360_flash_brightness_set()` is split from the public `flash_brightness_set()` to avoid framework-side spikes while still programming hardware during strobe transitions. Multicolor registration marks consumed channels in `leds_active`, making child-node layout important.

## `sources/bpf-next/drivers/leds/flash/leds-mt6370-flash.c`
- Purpose: MT6370 flash-only driver for one or two flash channels, including joint-output mode and V4L2 external strobe support.
- Important symbols/configuration: `struct mt6370_priv` mirrors MT6360’s shared-engine bookkeeping with `fled_strobe_used`, `fled_torch_used`, and `leds_active`. `struct mt6370_led` wraps a single `led_classdev_flash`; `MT6370_LED_JOINT` represents a logical LED spanning both outputs. Helper `_mt6370_flash_brightness_set()` splits flash current across channels in joint mode.
- Dependencies/integration: platform child with parent regmap; child fwnodes use `led-sources` to bind one or both hardware outputs. Each child registers via `devm_led_classdev_flash_register_ext()` and, if enabled, `v4l2_flash_init()`.
- Risks/study notes: unlike MT6360, there is no remove callback; resource cleanup relies on devm and explicit V4L2 release actions. The bookkeeping bitmaps use `BIT(led->led_no)`, and `led_no == MT6370_LED_JOINT` maps to bit 2 rather than per-channel bits, so joint-mode state is logically separate from channel-use tracking. Current splitting uses integer division and remainder, so channel asymmetry of one step is expected.

## `sources/bpf-next/drivers/leds/flash/leds-qcom-flash.c`
- Purpose: Qualcomm PMIC flash-module driver supporting multiple hardware generations (3-channel and 4-channel variants), multi-channel logical LEDs, thermal/current budgeting, LED flash class, and V4L2 external strobe.
- Important symbols/configuration: `struct qcom_flash_data` owns regmap fields, a shared current budget (`total_ma`), hardware type/revision, enabled-channel mask, and V4L2 handles. `struct qcom_flash_led` represents one logical LED that may span multiple channels. Key logic lives in `update_allowed_flash_current()`, `set_flash_current()`, `set_flash_timeout()`, `set_flash_strobe()`, and `qcom_flash_register_led_device()`.
- Dependencies/integration: platform driver matched by `"qcom,spmi-flash-led"`; parent regmap and a `reg` base address are mandatory. The driver dynamically selects `reg_field` layouts based on subtype registers and revision. Child nodes describe channel membership through `led-sources` and current/time limits.
- Risks/study notes: this is the most policy-heavy driver here. It temporarily rewrites thermal-threshold registers to estimate safe current before each strobe/torch allocation, then restores them; any failure in that path can affect subsequent safety behavior. The remove/release loops index `v4l2_flash[leds_count]` before decrement, which looks off-by-one against the incremented registration count. Channel IDs are 1-based in DT but converted to 0-based internally.

## `sources/bpf-next/drivers/leds/flash/leds-rt4505.c`
- Purpose: regmap/I2C flash+torch driver for Richtek RT4505 with LED flash class and V4L2 external strobe support.
- Important symbols/configuration: `struct rt4505_priv` owns regmap, mutex, a single `led_classdev_flash`, and optional `v4l2_flash`. Register handling centers on `RT4505_REG_CONFIG`, `RT4505_REG_ILED`, `RT4505_REG_ENABLE`, and `RT4505_REG_FLAGS`. Torch brightness and flash current/time are converted directly from framework settings to register fields.
- Dependencies/integration: DT-compatible `"richtek,rt4505"`; expects one child node carrying torch current, flash current, and flash timeout properties. Registers are exposed through a simple access-filtered regmap.
- Risks/study notes: the driver resets hardware on probe and again on shutdown, which is good for fail-safe behavior. It uses explicit brightness getter logic by reading back enable/current registers. V4L2 release happens only in `.remove`, so probe failures after `v4l2_flash_init()` would need careful review, though the visible path returns immediately on error.

## `sources/bpf-next/drivers/leds/flash/leds-rt8515.c`
- Purpose: GPIO-driven flash/torch driver for an older Richtek RT8515-like part with no register interface, using pulse counts on GPIOs to step intensity and a timer to auto-power down flash.
- Important symbols/configuration: `struct rt8515` stores two GPIOs (`enable_torch`, `enable_flash`), optional regulator pointer, powerdown timer, timeout, and computed max flash/torch intensity. `rt8515_gpio_brightness_commit()` encodes brightness by toggling a GPIO line repeatedly.
- Dependencies/integration: platform driver matched by `"richtek,rt8515"`; DT child provides `flash-max-microamp`, `led-max-microamp`, and optionally `flash-max-timeout-us`. Parent fwnode also carries resistor values `richtek,rfs-ohms` and `richtek,rts-ohms` used to estimate hardware current ceilings. Registers into LED flash class and optionally V4L2 flash.
- Risks/study notes: `struct regulator *reg` exists but is never requested or used in the visible code. Brightness programming is timing-sensitive and inherently approximate because it depends on GPIO pulse counts. Flash state is represented by a pending timer rather than hardware readback. V4L2 init failure is tolerated, leaving only the classdev path active.

## `sources/bpf-next/drivers/leds/flash/leds-sgm3140.c`
- Purpose: very small GPIO/regulator flash+torch driver for SGM3140-compatible charge-pump parts, using one enable GPIO, one flash GPIO, and a timer-based flash timeout.
- Important symbols/configuration: `struct sgm3140` holds the flash class device, GPIOs, regulator, `enabled` state, and timeout/max_timeout. Flash ops only manage strobe state and timeout; torch mode is represented as plain LED brightness on/off.
- Dependencies/integration: platform driver matched by `"ocs,ocp8110"`, `"richtek,rt5033-led"`, or `"sgmicro,sgm3140"`. One child node supplies `flash-max-timeout-us`. The driver registers a `led_classdev_flash` and optional `v4l2_flash`.
- Risks/study notes: there is no mutex, so GPIO/regulator transitions rely on the LED core’s call discipline and the simple state machine. Timeout is implemented entirely in software by the powerdown timer. Probe error handling manually drops the child fwnode only on failure; success relies on normal ownership flow.
