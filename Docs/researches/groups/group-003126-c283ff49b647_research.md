## `sources/bpf-next/drivers/regulator/max20086-regulator.c`
- Purpose: I2C regulator driver for MAX20086..MAX20089 camera power protectors, exposing up to 4 switchable outputs as regulator framework supplies and using a shared optional `enable` GPIO.
- Important symbols/config: `struct max20086_chip_info` selects device ID and output count; `MAX20086_REGULATOR_DESC()` builds four `OUTn` descriptors mapped onto `MAX20086_REG_CONFIG`; `max20086_parse_regulators_dt()` requires a `regulators` child and derives `boot_on`/`always_on` state from matched regulator init data.
- Dependencies/integration: built on `regmap`, `i2c`, `of_regulator_match`, `devm_regulator_register`; `max20086_i2c_probe()` validates silicon via `MAX20086_REG_ID`, disables all interrupts in `MAX20086_REG_MASK`, then registers only the outputs valid for the matched chip variant.
- Risks/study notes: no IRQ/status handling yet, so faults are masked rather than surfaced; missing `regulators` DT node is fatal; regulator enable state depends on both config bits and the external `ena_gpiod`, so board power sequencing matters.

## `sources/bpf-next/drivers/regulator/max20411-regulator.c`
- Purpose: single-output buck regulator driver for MAX20411, mainly providing voltage selection and ramp timing.
- Important symbols/config: voltage mapping is linear from `MAX20411_BASE_UV` with `MAX20411_UV_STEP`; descriptor `max20411_desc` uses `vsel_reg=0x7` and slew/ramp metadata from register `0x6`; `max20411_enable_time()` computes startup time from current programmed voltage and one of `max20411_slew_rates[]`.
- Dependencies/integration: `devm_regmap_init_i2c`, `of_get_regulator_init_data()`, direct `gpiod_get(..., "enable", GPIOD_ASIS)`, then `devm_regulator_register`; only one regulator is registered from the device node itself, not a child `regulators` container.
- Risks/study notes: driver hard-fails if regulator init data is absent; `gpiod_get()` is not device-managed here, so lifetime relies on regulator core path rather than explicit cleanup; no explicit enable/disable ops, so it models a programmable rail more than a full power gate.

## `sources/bpf-next/drivers/regulator/max5970-regulator.c`
- Purpose: platform-side regulator and monitoring driver for MAX5970/MAX5978 hot-swap switches, combining regulator controls, hwmon telemetry, and IRQ-based fault reporting.
- Important symbols/config: `struct max5970_regulator` stores ADC/current-range calibration and shunt value; `max5970_read_adc()` decodes 10-bit ADC pairs; regulator ops add UVP/OVP/OCP programming via `max597x_set_uvp/ovp/ocp`; hwmon visibility depends on per-channel shunt data from DT property `shunt-resistor-micro-ohms`.
- Dependencies/integration: depends on parent MFD regmap/macros from `<linux/mfd/max5970.h>`, registers two `sw*` regulators, optionally a hwmon device, and a `devm_regulator_irq_helper()` notifier path that maps FAULT0/1/2 plus STATUS0 into regulator events/errors.
- Risks/study notes: `data` passed into IRQ setup is the last allocated per-channel struct, but IRQ logic assumes shared device-level data (`num_switches`, `regmap`), so it works only because those fields are duplicated; fault registers are read-and-cleared, so consumers must react promptly; OCP disable is emulated by programming max threshold, not a true hardware off switch.

## `sources/bpf-next/drivers/regulator/max77503-regulator.c`
- Purpose: minimal single-buck I2C regulator driver for MAX77503.
- Important symbols/config: descriptor `max77503_regulators_desc` exposes linear voltage range `800mV..5.0?` actually `0x00..0x54` at `50mV` steps from `800000uV`, current limit via one-bit `MAX77503_BIT_CURR_LIM`, active discharge, and soft-start from `MAX77503_REG_CFG`.
- Dependencies/integration: uses standard regmap-backed regulator helpers only; probe initializes regmap on the I2C client and registers one regulator against the device node.
- Risks/study notes: very small driver surface, but no chip-ID validation or variant detection; `.max_register = 0x2` while only registers `0x00` and `0x01` are named, so reserved/register map assumptions come from datasheet not code comments.

## `sources/bpf-next/drivers/regulator/max77541-regulator.c`
- Purpose: platform regulator driver for MAX77540/MAX77541, exposing two bucks with pickable voltage range banks.
- Important symbols/config: `max77540_buck_ranges[]` and `max77541_buck_ranges[]` encode different voltage tables; `linear_range_selectors_bitfield = max77541_buck_volt_range_sel` ties selector-bank choice to `MAX77541_REG_Mx_CFG1`; `max77541->id` from parent MFD chooses which descriptor array to use.
- Dependencies/integration: depends entirely on parent `struct max77541` and register definitions from `<linux/mfd/max77541.h>`; registers two platform regulators on a child device named `max77540-regulator` or `max77541-regulator`.
- Risks/study notes: no custom DT parsing or runtime validation beyond parent ID; configuration is fully delegated to generic pickable-regmap helpers, so correctness hinges on the MFD register definitions and range arrays matching silicon exactly.

## `sources/bpf-next/drivers/regulator/max77620-regulator.c`
- Purpose: large PMIC regulator driver for MAX77620/MAX20024/MAX77663, handling SD/LDO rails, FPS sequencing, power modes, suspend/resume reprogramming, slew-rate control, and variant-specific tables.
- Important symbols/config: `struct max77620_regulator_info` combines register layout and `regulator_desc`; `RAIL_SD`/`RAIL_LDO` macros generate per-rail descriptors; `max77620_of_parse_cb()` consumes multiple `maxim,*fps*`, `maxim,power-ok-control`, and `maxim,ramp-rate-setting` properties and immediately calls `max77620_init_pmic()`.
- Dependencies/integration: platform child under an MFD parent (`struct max77620_chip`), using shared regmap and variant-specific descriptor arrays; suspend/resume hooks rewrite FPS slots/sources and power-ok configuration; `device_set_of_node_from_dev()` intentionally reuses the parent OF node.
- Risks/study notes: parse callback has side effects during registration, so DT parsing and hardware programming are tightly coupled; many rails differ only by tables/macros, so off-by-one or wrong variant table selection would be hard to spot; remote-sense fields exist in metadata but are not acted on in visible code.

## `sources/bpf-next/drivers/regulator/max77650-regulator.c`
- Purpose: regulator child driver for MAX77650/MAX77651 PMICs, exposing one LDO and three SBB rails with chip-revision-specific voltage behavior.
- Important symbols/config: custom enable semantics come from `max77650_regulator_is_enabled/enable/disable` using `regB` and `MAX77650_REGULATOR_EN_CTRL_MASK`; MAX77651 SBB1 uses pickable linear ranges via `max77651_sbb1_volt_ranges[]`; probe reads `MAX77650_REG_CID` to choose between MAX77650 and MAX77651 descriptor variants.
- Dependencies/integration: platform driver under `max77650` MFD; borrows parent regmap and OF node when child lacks one; current-limit and active-discharge handling are mostly generic regmap helpers.
- Risks/study notes: enable-state logic treats anything except explicit `MAX77650_REGULATOR_DISABLED` as enabled, matching hardware encoding but easy to misread; SBB descriptor selection is runtime and CID-dependent, so incorrect CID decode would silently register wrong voltage tables.

## `sources/bpf-next/drivers/regulator/max77675-regulator.c`
- Purpose: newer ADI I2C regulator driver for MAX77675, exposing four SBB rails plus global chip configuration and basic fault reporting.
- Important symbols/config: extensive register/bit definitions back `max77675_apply_config()` for global EN mode, latency, drive strength, DVS slew, debounce, reset time, bias, and SIMO-LDO behavior; per-regulator DT parsing uses `adi,fps-slot` and `adi,fixed-slew-rate`; regulators all use the 25mV range constants despite separate 12.5mV definitions existing.
- Dependencies/integration: pure I2C/regmap/regulator driver with a manual scan of `regulators` child nodes before `devm_regulator_register`; `max77675_get_error_flags()` maps global interrupt bits to regulator errors without installing an IRQ handler.
- Risks/study notes: duplicated `MAX77675_STAT_STAT_EN_*` defines and many unused macros suggest churn; the 12.5mV range constants are visible but unused, so current driver only models one step-size mode; fault handling is polling-only and `INT_GLBL` is not cleared here.

## `sources/bpf-next/drivers/regulator/max77686-regulator.c`
- Purpose: PMIC regulator driver for MAX77686 with 26 LDOs and 9 bucks, including GPIO-controlled enables for a subset and suspend-mode support.
- Important symbols/config: `max77686_get_opmode_shift()` and `max77686_map_normal_mode()` abstract the awkward per-rail opmode encoding; descriptor macros generate many rails with different ops/ranges; `max77686_of_parse_cb()` optionally grabs `maxim,ena` GPIO for BUCK8/9 and LDO20-22 and rewrites enable mode to `MAX77686_GPIO_CONTROL`.
- Dependencies/integration: platform child under `max77686` MFD; all voltage ops are generic regmap helpers except enable/suspend policies; DVS bucks use `max77686_buck_dvs_ramp_table`.
- Risks/study notes: driver caches desired opmode in software and relies on it for later enable/suspend transitions; if hardware state changes outside the driver, cached state may drift; only specific rails support GPIO-controlled “normal” remapping, which is easy to miss when debugging suspend behavior.

## `sources/bpf-next/drivers/regulator/max77693-regulator.c`
- Purpose: shared regulator driver for MAX77693 and MAX77843 charger/safeout blocks, mostly safeout voltage outputs plus a charger-current regulator abstraction.
- Important symbols/config: `struct chg_reg_data` captures per-chip current register layout; `max77693_chg_get/set_current_limit()` treat first several selector values as a single 60mA step; `max77693_get_regmap()` routes MAX77843 charger accesses to `regmap_chg` while safeouts stay on the main regmap.
- Dependencies/integration: platform driver keyed by device ID `TYPE_MAX77693` vs `TYPE_MAX77843`, using parent MFD-provided regmaps and different descriptor arrays.
- Risks/study notes: comment explicitly notes MAX77693 path actually manipulates maximum input current rather than fast-charge current, so the regulator abstraction is semantically imperfect; driver passes charger `chg_reg_data` as shared `driver_data` for all registered regulators, which is fine only because safeout ops ignore it.

## `sources/bpf-next/drivers/regulator/max77802-regulator.c`
- Purpose: large PMIC regulator driver for MAX77802, covering 10 bucks and a broad LDO set with multiple enable-control logics and suspend semantics.
- Important symbols/config: `max77802_get_opmode_shift()` handles three enable encoding families; separate ops tables model logic1/logic2 LDOs and different buck groups; descriptor macros encode supply names, voltage ranges, and per-group ramp tables (`max77802_buck234_ramp_table`, `max77802_buck16_ramp_table`).
- Dependencies/integration: platform child under `max77686`-family MFD, using parent regmap; probe reads each rail’s current enable register to seed cached `opmode[]`, defaulting OFF to NORMAL after warm reboot.
- Risks/study notes: suspend-mode behavior is intentionally forgiving and sometimes warns without failing, so bad board constraints may be easy to miss; correctness depends heavily on the hard-coded rail/group classification baked into macros and `get_opmode_shift()`.

## `sources/bpf-next/drivers/regulator/max77826-regulator.c`
- Purpose: straightforward I2C driver for MAX77826 PMIC regulators: 15 LDOs, 1 buck, and 1 buck-boost.
- Important symbols/config: `MAX77826_LDO`/`MAX77826_BUCK` macros generate descriptors from contiguous register layout; only buck adds `set_voltage_time_sel` via `max77826_set_voltage_time_sel()` using a fixed 12.5mV/us ramp assumption.
- Dependencies/integration: pure regmap-backed I2C regulator provider; probe registers all rails unconditionally and then reads `MAX77826_REG_DEVICE_ID` only for debug logging.
- Risks/study notes: no DT-based pruning or chip-ID validation before registration; `struct max77826_regulator_info` stores only regmap and is otherwise unused, so most behavior is table-driven and minimal.

## `sources/bpf-next/drivers/regulator/max77838-regulator.c`
- Purpose: simple I2C regulator driver for MAX77838 exposing four LDOs and one buck with active-discharge support.
- Important symbols/config: descriptors are generated by `MAX77838_LDO()` and `MAX77838_BUCK_DESC`, all using shared regmap-backed ops; enable bits live in a single `MAX77838_REG_EN` register while active-discharge lives in each output’s config register.
- Dependencies/integration: no custom DT parsing beyond standard regulator child matching; probe registers all regulators and logs device ID if readable.
- Risks/study notes: like MAX77826, there is no early silicon check or variant discrimination; any board-specific rail constraints must come from regulator core data since this driver adds no policy.

## `sources/bpf-next/drivers/regulator/max77857-regulator.c`
- Purpose: shared single-regulator driver for MAX77831/MAX77857/MAX77859/MAX77859A buck-boost converters, with variant-specific voltage encoding, mode control, status/error reporting, and optional current-limit support on 59A.
- Important symbols/config: `enum max77857_id` drives runtime descriptor mutation; MAX77859 uses 10-bit voltage selectors written via `regmap_bulk_write()` plus `MAX77859_CONT3_DVS_START`; resistor-divider DT properties `adi,rtop-ohms`/`adi,rbot-ohms` rewrite the exposed linear range at probe time.
- Dependencies/integration: I2C/regmap driver using one mutable global `max77857_regulator_desc`; reads optional `adi,switch-frequency-hz` and adjusts ramp table selection for MAX77831/MAX77857.
- Risks/study notes: descriptor and linear-range arrays are global mutable state, so multiple device instances or mixed variants in one system could interfere with each other; `dev_set_drvdata(dev, (void *)id)` stores an enum as a pointer for `volatile_reg`, which is intentional but brittle.

## `sources/bpf-next/drivers/regulator/max8649.c`
- Purpose: legacy I2C driver for a single MAX8649 DCDC regulator, including force-PWM mode, ramp-based enable timing, and optional external clock/ramp configuration from platform data.
- Important symbols/config: `dcdc_desc` is a single global descriptor whose `vsel_reg` is chosen from `pdata->mode`; `max8649_enable_time()` derives startup delay from the active VID register plus `MAX8649_RAMP`; `MAX8649_CONTROL` uses inverted enable semantics.
- Dependencies/integration: platform-data-driven only; probe configures VID pins, external sync, ramp timing, and ramp-down directly through regmap before registering the regulator.
- Risks/study notes: global mutable `dcdc_desc.vsel_reg` means multiple instances would race; there is no DT path and no defensive checks for missing `pdata`, so this is tightly coupled to board code.

## `sources/bpf-next/drivers/regulator/max8660.c`
- Purpose: write-only-device regulator driver for MAX8660/MAX8661 using software shadow registers to emulate readable state for 5 exposed rails.
- Important symbols/config: `struct max8660` keeps `shadow_regs[]`; `max8660_write()` merges masked updates into the cached image before SMBus writes; separate ops exist for DCDC V3/V4, LDO5, and shared LDO6/7 behavior; DT parsing builds `max8660_platform_data` by matching `regulators` subnodes.
- Dependencies/integration: I2C SMBus byte-data driver with strong platform-data/DT dependency; registration order is preceded by full shadow-register initialization to avoid glitches on shared registers.
- Risks/study notes: because hardware is write-only, boot-time assumptions are approximate and comments explicitly call out incomplete initialization fidelity; ops are mutated at probe when `en34_is_high` disables software toggling, so behavior depends on board wiring.

## `sources/bpf-next/drivers/regulator/max8893.c`
- Purpose: tiny I2C/regmap driver exposing one buck and five LDOs for MAX8893.
- Important symbols/config: all rails share the same generic `max8893_ops`; descriptor table hard-codes register offsets, voltage ranges, and enable bits.
- Dependencies/integration: probe initializes a regmap and registers every descriptor; DT support is only via standard `compatible = "maxim,max8893"` matching and regulator child names.
- Risks/study notes: `config.regmap` is never assigned before `devm_regulator_register()`, so all `*_regmap` helper ops would lack a regmap and likely fail at runtime; this is the most obvious visible bug in the file.

## `sources/bpf-next/drivers/regulator/max8907-regulator.c`
- Purpose: regulator child driver for MAX8907, covering SD rails, many LDOs, fixed rails, battery-backed outputs, and 5V/3.3V outputs with hardware-controlled fallbacks.
- Important symbols/config: descriptor macros (`REG_LDO`, `REG_OUT5V`, `REG_BBAT`, etc.) generate the rail table; DT parsing uses a static `max8907_matches[]`; probe duplicates descriptor array into writable storage to patch SD1 voltage range for revision-B silicon and to swap ops to `*_hwctl_ops` if hardware sequencing is not I2C-controlled.
- Dependencies/integration: platform driver under `max8907` MFD using `regmap_gen`; BBAT/SDBY/VRTC rails are dynamically pointed at the MBATT supply name discovered from init data.
- Risks/study notes: probe mutates `idata->supply_regulator` for some rails and assumes `idata` exists, so null init-data handling is fragile; hardware-control detection changes the available regulator ops after reading enable registers, which affects whether consumers can toggle rails.

## `sources/bpf-next/drivers/regulator/max8925-regulator.c`
- Purpose: regulator subdevice driver for MAX8925, instantiated per rail from platform resources and supporting SDV/LDO rails plus SD1 suspend DVM.
- Important symbols/config: `struct max8925_regulator_info` embeds a mutable `regulator_desc` plus the voltage and enable register addresses; `max8925_set_dvm_voltage/enable/disable()` implement suspend-voltage control only for SDV descriptors via `SD1_DVM_*` constants.
- Dependencies/integration: platform probe locates the target rail by matching the platform `IORESOURCE_REG` start address to `vol_reg` in the static info array, then registers exactly one regulator for that child device.
- Risks/study notes: the static `max8925_regulator_info[]` is mutated to store `ri->i2c`, so multiple chips would share descriptor/state objects; only the resource lookup distinguishes which regulator instance a child device represents.

## `sources/bpf-next/drivers/regulator/max8952.c`
- Purpose: single-regulator MAX8952 driver using GPIO-selected DVS states rather than pure register-programmed voltage selection.
- Important symbols/config: `max8952_platform_data`/DT provide four `dvs_mode` voltages, `default_mode`, sync frequency, and ramp speed; `max8952_set_voltage_sel()` just flips `vid0`/`vid1` GPIOs, while `max8952_list_voltage()` maps selectors through the preprogrammed `dvs_mode[]` array.
- Dependencies/integration: requires platform data or DT-derived equivalent; regulator enable is optionally delegated to a non-devm `max8952,en` GPIO passed as `ena_gpiod`; actual chip mode registers are preloaded in probe to match board DVS configuration.
- Risks/study notes: DVS is disabled unless both VID GPIOs exist, in which case the driver also changes pulldown policy on EN/VID pins; voltage selector semantics are board-defined, not intrinsic linear register values, so reviewing DT/platform data is essential.

## `sources/bpf-next/drivers/regulator/max8973-regulator.c`
- Purpose: regulator driver for MAX8973 and MAX77621 step-down converters, with optional external enable, GPIO-selected dual VOUT banks, programmable ramp/current-limit behavior, and MAX77621 thermal reporting.
- Important symbols/config: `find_voltage_set_register()` implements an LRU policy across `VOUT` and `VOUT_DVS` so GPIO-switched voltage banks can be reused; `max8973_init_dcdc()` translates many platform/DT flags into `CONTROL1/2`; DT parsing understands `maxim,*` feature booleans plus `junction-warn-millicelsius`.
- Dependencies/integration: I2C/regmap driver using optional `maxim,dvs` and `maxim,enable` GPIOs; MAX77621 path additionally registers a thermal zone and IRQ-driven updates from CHIPID1 status.
- Risks/study notes: LRU and mutable ops/descriptor setup make probe logic stateful and nontrivial; when no DVS GPIO exists the driver rewrites ops to plain regmap helpers and fixes `vsel_reg`, so behavior differs significantly by board wiring; external-enable mode for MAX8973 disables the hardware EN bit and relies on GPIO/regulator-core integration instead.
