## `sources/bpf-next/drivers/regulator/tps6594-regulator.c`
- Purpose: regulator driver for TI TPS6594/TPS6593, TPS65224/TPS652G1, and LP8764 PMIC variants; it describes BUCK/LDO regulators, multi-phase combinations, and regulator/error IRQ wiring.
- Key symbols/config: `TPS6594_REGULATOR()` builds `regulator_desc` entries; per-chip `tps6594_regulator_desc` selects descriptor tables, IRQ tables, and external monitor IRQ coverage; voltage behavior is encoded in `linear_range` arrays and `regulator_ops` sets for BUCKs/LDOs.
- Integration, risks, study notes: probe depends on parent `struct tps6594`, regmap, DT node names matching `buck12`/`buck34`/etc, and named platform IRQs; visible bug risk: external IRQs allocate `struct tps6594_ext_regulator_irq_data` but register `tps6594_regulator_irq_handler()`, which expects `struct tps6594_regulator_irq_data` and dereferences `rdev`; multi-phase DT scanning also dereferences `np`/parents without NULL checks.

## `sources/bpf-next/drivers/regulator/tps68470-regulator.c`
- Purpose: exposes TPS68470 PMIC rails (`CORE`, `ANA`, `VCM`, `VIO`, `VSIO`, `AUX1`, `AUX2`) through the regulator framework, with a special clock dependency for the core buck.
- Key symbols/config: `tps68470_regulator_enable()` and `_disable()` wrap regmap enable/disable and manage `tps68470-clk` for `TPS68470_CORE`; voltage encoding uses `tps68470_ldo_ranges[]` and `tps68470_core_ranges[]`; `VIO` uses `tps68470_always_on_reg_ops` and has no software enable path.
- Integration, risks, study notes: depends on parent regmap from the MFD driver, platform data `tps68470_regulator_platform_data`, and a named clock; `subsys_initcall()` is used to win ACPI probe ordering for camera sensor dependencies; visible risk is state skew if `clk_disable_unprepare()` succeeds but `regulator_disable_regmap()` fails for `CORE`.

## `sources/bpf-next/drivers/regulator/twl-regulator.c`
- Purpose: legacy TWL4030/TWL5030/TPS659x0 regulator driver covering adjustable LDOs, SMPS rails, and fixed rails via TWL PM receiver/powerbus register programming.
- Key symbols/config: `struct twlreg_info` carries per-regulator register base, resource ID, voltage table/remap, and descriptor; `twl4030reg_*()` handles group membership and state-machine mode changes, while `twl4030ldo_ops`, `twl4030smps_ops`, and `twl4030fixed_ops` expose regulator-core callbacks; compatibility is matched per-regulator through `twl_of_match[]`.
- Integration, risks, study notes: depends on `twl_i2c_*()` accessors, OF init data from `of_get_regulator_init_data()`, and TI-specific PM master/powerbus semantics; unsupported voltage entries are modeled with `UNSUP_MASK`; `twl4030smps_set_voltage()` does not validate `max_uV` and writes a computed raw selector directly, so range/sanity reasoning is worth checking upstream.

## `sources/bpf-next/drivers/regulator/twl6030-regulator.c`
- Purpose: split-out TWL6030/TWL6032 regulator driver handling LDOs, fixed rails, and 6032 SMPS rails with per-chip state register semantics.
- Key symbols/config: `struct twlreg_info` adds `flags` used for `SMPS_OFFSET_EN`, `SMPS_EXTENDED_EN`, and `TWL_6030_WARM_RESET`; `twl6030ldo_ops` and `twlsmps_ops` implement LDO/SMPS behavior, while `TWL6030_ADJUSTABLE_*` and `TWL6032_ADJUSTABLE_*` macros populate descriptors and OF matches.
- Integration, risks, study notes: depends on TWL MFD helpers, OF init data, optional `ti,retain-on-reset`, and EPROM-derived offset/multiplier bits from `TWL6030_SMPS_OFFSET`/`_MULT`; `twl6030coresmps_ops` for `VDD1/2/3` are stubs returning `-ENODEV`, so those regulators register but provide no real voltage control here; helper reads for SMPS offset/mult ignore I2C read failures.

## `sources/bpf-next/drivers/regulator/uniphier-regulator.c`
- Purpose: very small MMIO/regmap-backed regulator controller for UniPhier USB3 VBUS power switching, with per-SoC clock/reset requirements.
- Key symbols/config: `struct uniphier_regulator_soc_data` selects clocks, resets, one `regulator_desc`, and one `regmap_config`; the only exposed rail is `vbus`, enabled by writing `USB3VBUS_REG_EN | USB3VBUS_REG`.
- Integration, risks, study notes: probe maps one MMIO region, bulk-enables listed clocks, deasserts resets, creates an MMIO regmap, then registers a single regulator using DT init data; removal reasserts resets and disables clocks; study focus is mostly on the resource bring-up/tear-down path since voltage selection/current limiting are absent.

## `sources/bpf-next/drivers/regulator/userspace-consumer.c`
- Purpose: creates a userspace-facing consumer device that can bulk-enable/disable one or more existing regulators through sysfs.
- Key symbols/config: `userspace_consumer_data` stores `enabled`, `no_autoswitch`, and `regulator_bulk_data`; sysfs attributes `name` and `state` are created manually, with OF fallback creating a single `"vout"` supply and forcing `no_autoswitch = true`.
- Integration, risks, study notes: depends on regulators being obtainable with `devm_regulator_bulk_get_exclusive()` and optionally on platform data `regulator_userspace_consumer_data`; the driver models only a binary enabled/disabled state and seeds it from `pdata->supplies[0].consumer`, so multi-supply state can be lossy; invalid sysfs writes log errors but still return `count`, which hides failure from userspace.

## `sources/bpf-next/drivers/regulator/vctrl-regulator.c`
- Purpose: synthetic “voltage controlled regulator” that translates an output rail request into a control-supply voltage request on another regulator named `"ctrl"`.
- Key symbols/config: `vctrl_parse_dt()` consumes `regulator-min/max-microvolt`, `ctrl-voltage-range`, optional `ovp-threshold-percent`, and `min-slew-down-rate`; continuous supplies use `vctrl_ops_cont`, discrete supplies build `vtable[]` via `vctrl_init_vtable()` and use selector-based ops with precomputed OVP-safe downward steps.
- Integration, risks, study notes: depends on one upstream regulator consumer (`devm_regulator_get(..., "ctrl")`) and then hands that relation to the regulator core using `supply_name = "ctrl"`; visible bug risk in `vctrl_set_voltage_sel()` because it updates `vctrl->sel` before computing the sleep delay, making the computed delta zero; selector initialization also assumes the current control voltage exactly matches one table entry.

## `sources/bpf-next/drivers/regulator/vexpress-regulator.c`
- Purpose: Versatile Express regulator wrapper that reads/writes a single regmap value representing voltage in microvolts.
- Key symbols/config: `vexpress_regulator_get_voltage()` and `_set_voltage()` access regmap register `0`; probe allocates a runtime `regulator_desc`, marks it `continuous_voltage_range`, and chooses read-only vs read-write ops depending on whether DT constraints provide both `min_uV` and `max_uV`.
- Integration, risks, study notes: depends on `devm_regmap_init_vexpress_config()` and DT regulator init data; there is no explicit enable path, only voltage get/set; `set_voltage()` ignores `max_uV` and `selector`, so correctness relies on regulator-core constraint checks rather than driver-side validation.

## `sources/bpf-next/drivers/regulator/virtual.c`
- Purpose: test/debug virtual consumer that exposes sysfs knobs for requested voltage, current limit, and operating mode on an arbitrary regulator.
- Key symbols/config: `virtual_consumer_data` tracks requested min/max uV/uA, cached mode, and `enabled`; `update_voltage_constraints()` and `update_current_limit_constraints()` apply constraints and opportunistically enable/disable the backing regulator; sysfs attributes include `min_microvolts`, `max_microvolts`, `min_microamps`, `max_microamps`, and `mode`.
- Integration, risks, study notes: depends on `devm_regulator_get()` and uses `"default"` as the DT supply name when probed from OF; this is explicitly non-production and prints a one-time warning banner; one shared `enabled` flag is used for both voltage and current workflows, so simultaneous use of both constraint families can interact in surprising ways.

## `sources/bpf-next/drivers/regulator/vqmmc-ipq4019-regulator.c`
- Purpose: exposes the IPQ4019 SD/MMC I/O LDO selector as a simple voltage regulator named `vmmcq`.
- Key symbols/config: voltage table is fixed to `{1.5V, 1.8V, 2.5V, 3.0V}`; ops are table-based with regmap-backed selector get/set; the descriptor hardcodes `vsel_reg = 0` and `vsel_mask = 0x3`.
- Integration, risks, study notes: probe requires DT init data, maps one MMIO resource, wraps it in a 32-bit regmap, and registers the regulator; there are no enable/disable callbacks, so this driver is purely about selecting one of four voltage states.

## `sources/bpf-next/drivers/regulator/wm831x-dcdc.c`
- Purpose: multi-driver implementation for WM831x buck converters (`buckv`, `buckp`), boost converters, and “external power enable” rails, including DVS GPIO support and fault IRQ notification.
- Key symbols/config: `struct wm831x_dcdc` carries descriptor state plus DVS-related cached selectors and optional GPIO; `wm831x_buckv_ops` handles linear-range voltage control, current limits, suspend voltage/mode, and DVS switching; separate platform drivers are registered for `wm831x-buckv`, `wm831x-buckp`, `wm831x-boostp`, and `wm831x-epe`.
- Integration, risks, study notes: depends on WM831x MFD regmap/IRQ helpers, per-subdevice IORESOURCE_REG regions, optional platform data for DVS and init data, and named IRQs (`UV`, `HC`); visible bug risk: `wm831x_boostp_probe()` and `wm831x_epe_probe()` compute `ARRAY_SIZE(pdata->...)` before checking `pdata` for NULL, so missing platform data can crash early.

## `sources/bpf-next/drivers/regulator/wm831x-isink.c`
- Purpose: current-sink regulator driver for WM831x, modeling each sink as a regulator-current provider with overcurrent IRQ notification.
- Key symbols/config: enable is two-stage (`WM831X_CS1_ENA` then `WM831X_CS1_DRIVE`); current limits come from `wm831x_isinkv_values` via regmap `csel_reg/csel_mask`; probe registers one `wm831x-isink` platform driver instance per sink.
- Integration, risks, study notes: depends on WM831x parent regmap/IRQ helpers, per-sink IORESOURCE_REG mapping, and platform-provided init data; visible bug risk mirrors the DCDC file: `int id = pdev->id % ARRAY_SIZE(pdata->isink);` is evaluated before `pdata == NULL` is rejected.

## `sources/bpf-next/drivers/regulator/wm831x-ldo.c`
- Purpose: three related WM831x LDO drivers: general-purpose LDOs, analogue LDOs, and the always-on/alive LDO.
- Key symbols/config: `wm831x_gp_ldo_ops`, `wm831x_aldo_ops`, and `wm831x_alive_ldo_ops` differ in voltage ranges, mode handling, suspend-voltage programming, and bypass semantics; UV IRQs notify `REGULATOR_EVENT_UNDER_VOLTAGE` for GP/analogue variants.
- Integration, risks, study notes: depends on WM831x regmap/IRQ helpers, IORESOURCE_REG bases, and optional platform init data; GP LDOs expose richer mode optimization (`<20mA => STANDBY`, `<50mA => IDLE`); minor visible inconsistency: module alias uses `"platform:wm831x-aliveldo"` while driver name is `"wm831x-alive-ldo"`.

## `sources/bpf-next/drivers/regulator/wm8350-regulator.c`
- Purpose: large WM8350 PMIC regulator driver covering DCDC1-6, LDO1-4, ISINKA/B, plus exported helper APIs for slots, flash/current-sink setup, and LED/regulator instantiation.
- Key symbols/config: static `wm8350_reg[]` defines all regulator descriptors; DCDC1/3/4/6 use `wm8350_dcdc_ops` with mode/suspend voltage support, DCDC2/5 have restricted ops, LDOs use linear ranges, and ISINKs use custom enable sequencing plus current-limit tables.
- Integration, risks, study notes: probe expects the platform device itself to carry both init data and a `struct wm8350 *` driver datum, then registers the matching descriptor and hooks a per-regulator IRQ via `wm8350_register_irq()`; visible bug risk: probe never calls `platform_set_drvdata(pdev, rdev)`, but remove expects `platform_get_drvdata(pdev)` to return an `rdev`, so teardown can dereference NULL/garbage.

## `sources/bpf-next/drivers/regulator/wm8400-regulator.c`
- Purpose: regulator support for WM8400 exposing four LDOs and two DCDCs through simple static descriptors plus a helper for MFD-side subdevice registration.
- Key symbols/config: LDOs use `wm8400_ldo_ranges[]` and regmap-backed selector ops; DCDCs use linear voltage selectors and custom mode mapping where `FAST` means force-PWM active, `NORMAL` means active, and `IDLE` means standby in datasheet terms.
- Integration, risks, study notes: probe derives the parent `struct wm8400` from the platform device array element, uses parent regmap, and registers the descriptor at `pdev->id`; exported `wm8400_register_regulator()` seeds one `platform_device` slot per regulator, but it does not bounds-check `reg`, so callers must provide a valid index.

## `sources/bpf-next/drivers/regulator/wm8994-regulator.c`
- Purpose: two-LDO regulator driver for WM8994/WM8958/WM1811 codecs, with optional external enable GPIO handoff to the regulator core.
- Key symbols/config: `wm8994_ldo1_ops` is standard linear voltage control; `wm8994_ldo2_list_voltage()` is type-sensitive, especially for WM1811 where selector `0` is invalid; default consumer wiring targets `"AVDD1"` and `"DCVDD"` with default `REGULATOR_CHANGE_STATUS` constraints.
- Integration, risks, study notes: depends on WM8994 parent regmap/type, optional platform data, and optional parent-node GPIOs `"wlf,ldo1ena"`/`"wlf,ldo2ena"`; visible bug risk: `id` is computed with `ARRAY_SIZE(pdata->ldo)` before checking whether `pdata` exists, even though later logic supports missing platform data.

## `sources/bpf-next/drivers/remoteproc/Kconfig`
- Purpose: configuration menu for the remoteproc subsystem and its per-platform drivers.
- Key symbols/config: `REMOTEPROC` is the umbrella bool and selects `CRC32`, `FW_LOADER`, `VIRTIO`, and `WANT_DEV_COREDUMP`; `REMOTEPROC_CDEV` adds a userspace character device; vendor/platform options encode architecture constraints and helper selects, with hidden helper symbols such as `QCOM_PIL_INFO`, `QCOM_RPROC_COMMON`, `QCOM_Q6V5_COMMON`, and `ST_SLIM_REMOTEPROC`.
- Integration, risks, study notes: this file is the build-time dependency contract for `drivers/remoteproc/Makefile`; the Qualcomm entries have especially dense optional-dependency expressions (`X || X=n`) to permit broader build combinations, so tracing why a given object builds or not requires reading both this file and the Makefile together.

## `sources/bpf-next/drivers/remoteproc/Makefile`
- Purpose: maps remoteproc Kconfig symbols to concrete objects and aggregates the common framework sources into `remoteproc.o`.
- Key symbols/config: `remoteproc-y` includes `remoteproc_core`, coredump, debugfs, sysfs, virtio, and ELF-loader pieces; several drivers are single-object mappings, while some are composites (`mtk_scp.o mtk_scp_ipi.o`, `qcom_wcnss_pil-y := qcom_wcnss.o qcom_wcnss_iris.o`, TI K3 drivers sharing `ti_k3_common.o`).
- Integration, risks, study notes: it is entirely declarative but important for ABI/build composition: enabling `CONFIG_REMOTEPROC` pulls the framework, `CONFIG_REMOTEPROC_CDEV` adds the cdev layer separately, and helper symbols from Kconfig directly control whether shared Qualcomm/TI support objects are linked.

## `sources/bpf-next/drivers/remoteproc/da8xx_remoteproc.c`
- Purpose: TI DA8xx/OMAP-L138 remoteproc implementation for the DSP core, including boot/reset/clock control, fixed internal memories, reserved-memory hookup, and CHIPSIG-based virtqueue interrupts.
- Key symbols/config: `struct da8xx_rproc` stores `rproc`, three internal memory mappings, DSP clock/reset, IRQ metadata, and MMIO pointers for `chipsig` and `host1cfg`; `da8xx_rproc_ops` implements `.start`, `.stop`, and `.kick`; `da8xx_rproc_callback()` detects `SYSCFG_CHIPSIG0`, clears it, manually ACKs the IRQ chip, and wakes the threaded handler that services both vrings.
- Integration, risks, study notes: probe depends on a DSP clock, exclusive reset, DT reserved memory, three named memory რეს (`l2sram`, `l1pram`, `l1dram`), one IRQ, and MMIO resources named `chipsig` and `host1cfg`; recovery is explicitly disabled, boot addresses must be 1KB-aligned, and kicks always raise `SYSCFG_CHIPSIG2` regardless of `vqid`, so the design assumes very simple mailbox semantics.
