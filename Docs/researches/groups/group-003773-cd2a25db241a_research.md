## `sources/bpf-next/include/linux/mfd/88pm860x.h`
Purpose: primary shared MFD header for Marvell 88PM8606/88PM8607 PMICs. It exposes chip IDs, child-device IDs, extensive register/bit definitions, IRQ numbering, platform data, and low-level register helper prototypes.

Important symbols/configuration:
- `struct pm860x_chip` is the core per-device state: I2C clients for main/companion chips, `regmap`s, IRQ/oscillator locks, chip/version fields, IRQ base/mode, wakeup flag, and oscillator voting state.
- `struct pm860x_platform_data` wires subdevices: backlight, LED, RTC, touch, power, regulators, charger, companion I2C address, IRQ mode/base, port selection.
- Large register maps cover charger, regulators, GPADC, RTC, vibrator, LEDs/backlight, and interrupt blocks for both 8606 and 8607.
- Exported helpers like `pm860x_reg_read()`, `pm860x_set_bits()`, `pm8606_osc_enable()` define the expected access layer.

Dependencies/integration:
- Depends on Linux device/I2C/regmap/regulator/charger types, though this header only directly includes `linux/interrupt.h`; several pointer-only types are assumed to be declared elsewhere.
- Acts as the contract between the MFD core and child drivers for regulators, charger, RTC, touch, LEDs, backlight, and power monitoring.

Risks:
- The header mixes two chips in one namespace; consumers must avoid using 8606-only and 8607-only registers interchangeably.
- Some status bits such as `PM8607_STATUS_ONKEY` and above use shifts beyond 7, implying a multi-register logical status word rather than a single 8-bit register mask.
- `PM8607_LDO1` is defined twice; identical redefinition is harmless but signals maintenance risk.
- Inclusion fragility: pointer types like `struct regmap`, `struct regulator_init_data`, and `struct charger_desc` are referenced without local forward declarations.

Study notes:
- Read this as a hardware contract header first, not an algorithmic file.
- `osc_vote` plus `pm8606_ref_gp_and_osc_clients` suggests reference-counted shared oscillator ownership across child functions.
- `irq_mode` and `PM8607_B0_MISC1_INT_CLEAR`/`PM886_INT_RC/WC`-style bits are important for understanding interrupt clear semantics.

## `sources/bpf-next/include/linux/mfd/88pm886.h`
Purpose: compact MFD/shared register header for Marvell 88PM886 PMIC, focused on chip ID, interrupt, RTC, regulator, and GPADC definitions.

Important symbols/configuration:
- `struct pm886_chip` holds `i2c_client`, detected `chip_id`, and `regmap`.
- Register blocks are grouped by function: status/interrupts, misc powerdown, RTC counters/spares, LDO/BUCK enable and voltage-select registers, GPADC configuration and channel data.
- `PM886_PAGE_OFFSET_REGULATORS` and `PM886_PAGE_OFFSET_GPADC` indicate paged register spaces.
- GPADC helper macros define enable masks and conversion from bias index to current: `PM886_GPADC_INDEX_TO_BIAS_uA(i)`.

Dependencies/integration:
- Explicitly depends on I2C and regmap APIs via included headers.
- Likely shared by core MFD, regulator, RTC, onkey, and IIO/ADC consumers.

Risks:
- `PM886_REG_GPADC_CONFIG(n)` is a raw identity macro; callers must know the correct base offset/page externally.
- The header does not encode channel width/endian details beyond “2 bytes wide” for `VBAT_SLP`.
- `PM886_IRQ_ONKEY` is the only IRQ ID exposed here, so richer interrupt mapping must live elsewhere.

Study notes:
- This file is cleaner than `88pm860x.h`: fewer legacy patterns, more regmap-oriented.
- GPADC “enable all” masks are useful summary constants when reading init code.

## `sources/bpf-next/include/linux/mfd/aat2870.h`
Purpose: MFD interface header for the AnalogicTech/NVIDIA AAT2870 lighting/power chip, covering backlight, ALS, flash, and LDO subdevices.

Important symbols/configuration:
- Register map spans backlight (`AAT2870_BL*`), flash (`FLR/FM/FS`), ambient light sensing (`ALS_CFG*`, `ALS*`), and LDO control.
- `enum aat2870_id` enumerates logical subdevices: backlight plus four LDOs.
- `enum aat2870_current` encodes allowed backlight current steps.
- `struct aat2870_data` is the core runtime object with device/client pointers, mutex, register cache, enable GPIO, optional platform hooks, and abstracted `read/write/update` callbacks.
- `struct aat2870_platform_data` and `struct aat2870_bl_platform_data` configure enable GPIO, child devices, and backlight behavior.

Dependencies/integration:
- Uses debugfs and I2C headers directly.
- Integration is callback-driven: platform code can override chip init/uninit and register I/O behavior.

Risks:
- The register cache stores readable/writeable flags and value, so stale-cache behavior is a likely concern if hardware changes outside driver control.
- `en_pin < 0` is a sentinel convention rather than a typed GPIO descriptor, reflecting older GPIO APIs.
- Heavy platform-data dependence makes DT-based integration less obvious from this header alone.

Study notes:
- `struct aat2870_data` shows this driver family predates widespread regmap usage; it abstracts raw I2C operations manually.
- The subdevice model is explicit through `aat2870_subdev_info`.

## `sources/bpf-next/include/linux/mfd/abx500.h`
Purpose: generic access API for the ST-Ericsson ABx500 analog baseband/MFD family.

Important symbols/configuration:
- `struct abx500_init_settings` describes one `(bank, reg, setting)` tuple for initialization.
- Exported interruptible accessors cover single-register and page reads/writes plus masked updates.
- `struct abx500_ops` defines the pluggable backend API: chip ID, register/page access, masked writes, startup-event queries, IRQ state, and optional bank dump.
- `abx500_register_ops()` installs a backend on a core device; `abx500_remove_ops()` unregisters it.

Dependencies/integration:
- Includes regulator machine data only; otherwise uses opaque `struct device`.
- This is an abstraction boundary: subdrivers call generic helpers, while a specific AB8500/AB9540 core installs concrete ops.

Risks:
- API naming is legacy and mildly inconsistent; the comment mentions `abx500_mask_and_set_register_inerruptible()` while the symbol is `..._interruptible`.
- Banked addressing is central but not self-describing; callers must know correct bank/register layout.
- Because the interface is function-pointer based, missing op registration is a hard integration dependency.

Study notes:
- This header is the family-wide façade; `ab8500.h` is the concrete per-chip specialization.
- Startup-event and startup-IRQ helpers indicate early boot latched-event handling is a first-class use case.

## `sources/bpf-next/include/linux/mfd/abx500/ab8500-codec.h`
Purpose: platform-data definitions for the AB8500 audio/codec analog front-end.

Important symbols/configuration:
- Enums classify analog microphone wiring (`enum amic_type`), micbias source (`enum amic_micbias`), and ear common-mode voltage (`enum ear_cm_voltage`).
- `struct amic_settings` groups per-mic topology/bias assignments.
- `struct ab8500_codec_platform_data` packages microphone settings plus `ear_cmv`.

Dependencies/integration:
- Pure data header; no includes beyond guards.
- Intended to be embedded into broader AB8500 platform data and consumed by codec/audio drivers.

Risks:
- Entirely board-data driven; wrong enum choices directly translate to incorrect analog routing/biasing.
- `AMIC_MICBIAS_UNKNOWN` and `EAR_CMV_UNKNOWN` imply the consumer must validate or default missing settings.

Study notes:
- This is a narrow configuration contract, not a runtime API.
- The split between mic topology and bias source is the key detail for board bring-up.

## `sources/bpf-next/include/linux/mfd/abx500/ab8500-sysctrl.h`
Purpose: register and helper definitions for AB8500/AB9540 system-control register access.

Important symbols/configuration:
- `ab8500_sysctrl_read()` / `ab8500_sysctrl_write()` are the low-level API when `CONFIG_AB8500_CORE` is enabled.
- `ab8500_sysctrl_set()` and `ab8500_sysctrl_clear()` are inline masked-write helpers.
- Large register/bit catalog covers turn-on status, reset status, watchdog, low-battery, system clocks, SMPS clocks, RF clock buffers, dithering, SWAT, and AB9540-specific SYSCLK12 controls.

Dependencies/integration:
- Depends on `linux/bitops.h` for `BIT()`.
- Intended for low-level power/reset/clock control clients that need direct sysctrl register access.

Risks:
- When `CONFIG_AB8500_CORE` is disabled, read/write stubs return `0`; this is silent success, not `-ENODEV`, so misuse can be masked at build/runtime.
- Register addresses are 16-bit flattened values, not `(bank, reg)` pairs; callers must use the right addressing convention.
- This is a write-sensitive control surface: watchdog, reset, and clock bits are easy to misuse.

Study notes:
- The header is effectively a hardware reference sheet with thin wrappers.
- The `*_MASK`/`*_SHIFT` pairs signal fields that should be composed rather than treated as booleans.

## `sources/bpf-next/include/linux/mfd/abx500/ab8500.h`
Purpose: main concrete MFD/core header for the AB8500 chip family (AB8500, AB8505, AB9540, AB8540), defining versions, banks, IRQ namespace, core state, platform data, and revision helpers.

Important symbols/configuration:
- `enum ab8500_version` distinguishes chip families; `AB8500_CUT*` values encode chip revisions.
- Bank constants (`AB8500_SYS_CTRL1_BLOCK`, `AB8500_GPADC`, etc.) define the register map partitioning.
- Massive IRQ namespace enumerates family-wide logical IRQ IDs and documents which ones are absent on some variants.
- `struct ab8500` is the core runtime object: device, locks, transfer flag, Linux IRQ/domain, chip version/revision, low-level read/write callbacks, SPI buffers, IRQ mask caches, and IRQ-register offset table.
- `struct ab8500_platform_data` holds board init hook plus codec/sysctrl child pdata.
- Inline helpers like `is_ab8500_1p1_or_earlier()` centralize cut-based feature gating.

Dependencies/integration:
- Includes atomic/mutex/irqdomain; uses opaque `struct device`.
- Builds on the generic `abx500` layer conceptually, but exposes the concrete chip model for all AB8500-family subdrivers.

Risks:
- IRQ ID space is sparse and variant-dependent; consumers must gate use by chip family/revision.
- Commented incompatibilities are documentation only; nothing in the macros prevents accidental use on the wrong variant.
- Several revision helpers have very similar names (`is_ab8505_2p0`, `is_ab8505_2p0_earlier`, `is_ab9540_2p0_or_earlier`) and need careful reading.
- The file contains stubbed debug helpers that do nothing, so callers should not assume dump/debug availability.

Study notes:
- This is the central orientation file for the AB8500 family.
- The revision helper block is worth studying first because many downstream conditionals will depend on these exact predicates.

## `sources/bpf-next/include/linux/mfd/ac100.h`
Purpose: shared register header for the X-Powers AC100 codec/RTC combo IC.

Important symbols/configuration:
- `struct ac100_dev` holds `device` and `regmap`.
- Register map is divided cleanly into audio codec domains: PLL/clocking, three I2S interfaces, ADC/DAC digital controls, analog controls, ADC/DAC DAP blocks, SRC controls, and RTC/alarm/general-purpose registers.
- `AC100_RTC_GP(x)` is the only computed-address macro and exposes 16 RTC GP registers.

Dependencies/integration:
- Depends on regmap.
- Intended to be shared between MFD core and child codec/RTC drivers.

Risks:
- This header is register-only: no bitfield definitions, reset values, or access helpers, so consumers must encode bit meanings elsewhere.
- Mixed audio and RTC address space in one flat register namespace means page/domain assumptions matter.

Study notes:
- The file is a pure register catalog; grouping comments are the main semantic guide.
- DAP sections imply the codec exposes substantial programmable DSP-style filtering/AGC/DRC blocks.

## `sources/bpf-next/include/linux/mfd/adp5520.h`
Purpose: MFD/platform header for Analog Devices ADP5520/ADP5501 PMIC-style devices providing backlight, LEDs, GPIO, and keypad support.

Important symbols/configuration:
- Defines chip IDs (`ID_ADP5520`, `ID_ADP5501`) and a compact register map split into common backlight/ALS/LED registers plus ADP5520-only GPIO/keypad registers.
- Bit definitions cover mode status, interrupt enables, backlight control, ALS comparator config, LED enable modes, GPIO row/column masks, and keypad matrix encoding.
- Platform data is split by function: `adp5520_gpio_platform_data`, `adp5520_keys_platform_data`, `adp5520_leds_platform_data`, `adp5520_backlight_platform_data`, then aggregated in `adp5520_platform_data`.
- Exported helpers cover register read/write, bit set/clear, and notifier registration.

Dependencies/integration:
- Uses `struct led_info`, `struct notifier_block`, and `struct device` by pointer/reference; consumers need the broader LED/notifier context.
- Integration pattern is classic MFD: a core driver exposes helpers and child blocks use per-function platform data.

Risks:
- `#define ADP5520_BL_LVL ((x) << 5)` and `ADP5520_BL_LAW ((x) << 4)` visibly reference `x` without macro parameters; as written, those macros are unusable and likely a header bug.
- Legacy platform-data model dominates; modern firmware-node integration is not visible here.
- Some pins are multiplexed between LED and GPIO/keypad roles (`C3`, `R3`), so subdevice configs can conflict.

Study notes:
- Read the pin-role overlap carefully; many masks intentionally alias keypad, GPIO, and LED naming.
- Helper macros like `FADE_VAL`, `BL_CTRL_VAL`, and current-conversion macros summarize expected register encoding.

## `sources/bpf-next/include/linux/mfd/adp5585.h`
Purpose: shared MFD header for ADP5585/ADP5589 devices combining keypad, GPIO expander, reset logic, PWM, and event FIFO functionality.

Important symbols/configuration:
- Rich register/bit map for ID, interrupt status, FIFO events, GPI/GPO config, pull config, debounce, reset key sequences, PWM, pin muxing, oscillator/general config, and interrupt enable.
- Supports two related register layouts: ADP5585 and ADP5589, with separate max-register and event-range constants.
- `enum adp5585_variant` enumerates exact silicon variants.
- `struct adp5585_regs` abstracts variant-specific register offsets used by the driver.
- `struct adp5585_dev` is the core state: `regmap`, variant metadata, notifier chain, pin usage bitmap, key/reset/unlock configuration arrays, IRQ, polling/unlock timing, and cached `reset_cfg`.

Dependencies/integration:
- Uses `linux/bits.h`, `linux/notifier.h`, `regmap`, and core device infrastructure.
- Designed for a regmap-based MFD core that can spawn keypad/GPIO/PWM/reset consumers while also brokering event notifications.

Risks:
- Event numbering differs significantly between ADP5585 and ADP5589; code must use the correct `*_EVENT_START/END` range for translation.
- Pin muxing is dense and encoded through bitfield macros in `PIN_CONFIG_*`; incorrect use can repurpose pins from GPIO to PWM/reset/logic functions.
- Several fixed-size arrays in `struct adp5585_dev` (`unlock_keys[2]`, `reset1_keys[3]`, `reset2_keys[2]`) imply explicit upper bounds on programmable sequences.

Study notes:
- `struct adp5585_regs` is the key indirection layer for handling 5585 vs 5589 without scattering `if (variant)` logic.
- FIFO event macros (`ADP5585_KEV_EV_PRESS_MASK`, `ADP5585_KEY_EVENT_MASK`) are central to decoding keypad/GPI activity.

## `sources/bpf-next/include/linux/mfd/altera-a10sr.h`
Purpose: MFD/shared definitions for the Altera Arria10 MAX5 System Resource chip.

Important symbols/configuration:
- Addressing model distinguishes write and read registers by parity using `WRITE_REG_MASK` and `READ_REG_MASK`.
- GPIO/register helper macros compute register offset and bit position from a logical GPIO number: `ALTR_A10SR_REG_OFFSET(X)`, `ALTR_A10SR_REG_BIT(X)`, `ALTR_A10SR_REG_BIT_MASK(X)`.
- Register map covers version, LEDs, pushbutton/DIP switches, power-good signals, FMC/PCIe power, resets, SFP control, I2C master select, warm reset, and PMBus.
- `struct altr_a10sr` just stores `device` and `regmap`.

Dependencies/integration:
- Includes completion/list/mfd core/regmap/slab headers, though the visible struct only needs device/regmap.
- Intended as the shared contract for MFD child drivers managing board-control resources.

Risks:
- Read/write register parity is nonstandard; callers must use the provided macros rather than assuming linear register semantics.
- Valid bit ranges for outputs/inputs are documented by comments and macros, not strong typing.

Study notes:
- The GPIO math macros are the most important implementation detail; they encode the chip’s odd/even register layout.
- This header is board-management oriented, not a PMIC in the usual regulator sense.

## `sources/bpf-next/include/linux/mfd/altera-sysmgr.h`
Purpose: small helper interface for obtaining an Altera system-manager `regmap` from device-tree phandles.

Important symbols/configuration:
- `altr_sysmgr_regmap_lookup_by_phandle(struct device_node *np, const char *property)` is the sole exported API.
- If `CONFIG_MFD_ALTERA_SYSMGR` is disabled, the inline fallback returns `ERR_PTR(-ENOTSUPP)`.

Dependencies/integration:
- Depends on `err.h`, `errno.h`, and Stratix10 SMC firmware header.
- Integrates DT consumers with a system-manager MFD/provider.

Risks:
- Consumers must treat the return as an `ERR_PTR`, not `NULL`.
- This header exposes no register definitions; it is purely a lookup bridge.

Study notes:
- Compared with `ab8500-sysctrl.h`, the disabled-config stub here is safer because it returns an error pointer rather than success.

## `sources/bpf-next/include/linux/mfd/arizona/core.h`
Purpose: internal core header for Wolfson/Cirrus “Arizona” audio MFD devices, defining device types, core state, IRQ namespace, notifier plumbing, and chip-specific patch hooks.

Important symbols/configuration:
- `enum arizona_type` identifies supported chips (`WM5102`, `WM5110`, `WM8997`, `WM8280`, `WM8998`, `WM1814`, `WM1831`, `CS47L24`).
- IRQ IDs `ARIZONA_IRQ_*` define a 75-entry logical interrupt space spanning GPIO/jack detect/DSP/FLL/clock/error/short-circuit events.
- `struct arizona` is the central runtime object: `regmap`, device, supplies, `dcvdd`, platform data, IRQ chips, clock refs, MCLK handles, DAPM pointer, TDM settings, DAC compensation state, and notifier chain.
- Exported helpers manage 32 kHz clock reference counting and IRQ request/free/wake.
- Patch hooks (`wm5102_patch()`, `wm5110_patch()`, etc.) encode per-chip post-probe register fixups.

Dependencies/integration:
- Depends on clk, interrupt, notifier, regmap, regulator consumer, and `arizona/pdata.h`.
- Serves as the internal shared state for codec, jack-detect, regulator, GPIO, and DSP-facing Arizona subdrivers.

Risks:
- The IRQ namespace is large and multi-function; consumers must request the correct logical IRQ rather than raw regmap IRQ indices.
- `wm5102_patch()` is conditionally stubbed to return `0` when the config is off, so feature absence can look like success.
- Core state mixes power, clocks, audio-routing state, and notifier infrastructure; ordering bugs are plausible in users.

Study notes:
- `struct arizona` is the real “hub” object for the family.
- `blocking_notifier_head notifier` plus `arizona_call_notifiers()` shows the core is used as an event fanout point beyond pure IRQ handling.

## `sources/bpf-next/include/linux/mfd/arizona/pdata.h`
Purpose: platform-data definitions for Arizona-family devices, mainly GPIO defaults, clocking, jack/mic detection, biasing, input/output mode, and regulator-related configuration.

Important symbols/configuration:
- Bitfield macros `ARIZONA_GPN_*` define the packed GPIO default register format.
- Size constants (`ARIZONA_MAX_GPIO`, `ARIZONA_MAX_INPUT`, `ARIZONA_MAX_MICBIAS`, `ARIZONA_MAX_OUTPUT`, `ARIZONA_MAX_AIF`, `ARIZONA_MAX_PDM_SPK`) bound platform arrays.
- `struct arizona_micbias`, `struct arizona_micd_config`, and `struct arizona_micd_range` model mic-bias electrical settings and accessory-detection policy.
- `struct arizona_pdata` is extensive: reset GPIO, MICVDD/LDO1 regulator pdata, clock source, IRQ flags, GPIO defaults, AIF channel counts, jack-detect policy, HPDET settings, mic-detect timings/ranges/configs, DMIC refs, micbias configs, input modes, output mono/volume limits, PDM speaker format/mute, optional legacy IRQ GPIO, and general-purpose switch control.

Dependencies/integration:
- Includes DT bindings plus Arizona regulator pdata headers.
- Consumed by the Arizona core and likely by codec/jack-detect/regulator subdrivers.

Risks:
- Many arrays are indexed by implicit hardware order; wrong ordering will misconfigure inputs/outputs/biases without type-level protection.
- The header mixes electrical characteristics, policy, and board routing in one struct, increasing configuration surface area.
- `CONFIG_GPIOLIB_LEGACY` gates `irq_gpio`, so code using it must be config-aware.

Study notes:
- This file is board-integration heavy; the mic-detect and headset-identification fields are the densest part.
- `gpio_defaults[]` uses the packed `ARIZONA_GPN_*` bitfield format, so understanding those masks is essential for any board file review.
