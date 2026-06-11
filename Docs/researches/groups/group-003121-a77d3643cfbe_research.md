## `sources/bpf-next/drivers/regulator/ab8500.c`
- ST-Ericsson AB8500/AB8505 PMIC regulator driver. It models multiple LDO rails, chooses the chip-specific regulator table at probe time, parses DT regulator children, and registers each rail with the regulator core.
- Core symbols are `struct ab8500_regulator_info`, per-chip `ab8500_regulator_info[]` / `ab8505_regulator_info[]`, voltage tables, and register-init tables (`ab8500_reg_init[]`, `ab8505_reg_init[]`). The ops split along capability lines: voltage+mode, voltage-only, mode-only, fixed, and ANAMIC shared-mode variants.
- Hardware access depends on the ABX500 MFD layer (`abx500_mask_and_set_register_interruptible()`, `abx500_get_register_interruptible()`), parent chip identification helpers (`is_ab8505()`, `is_ab8500_1p1_or_earlier()`), and DT matching via `of_regulator_match()`.
- Integration detail: mode can live either in the enable register or a dedicated mode register; ANAMIC1/2 on AB8505 share a mode bit and are coordinated through `struct ab8500_shared_mode` plus `shared_mode_mutex`.
- Risks/quirks visible in code: global `abx500_regulator` state is process-wide rather than per-device; AUX3 gets a hardware-version-specific voltage-table override; shared-mode handling can intentionally suppress a low-power request if the paired rail still needs normal mode.
- Study notes: this is a data-driven Linux regulator driver where the interesting behavior is mostly in descriptor tables, not algorithmic logic.

## `sources/bpf-next/drivers/regulator/act8865-regulator.c`
- Unified regulator driver for ACT8600, ACT8846, and ACT8865 PMICs over I2C. It selects one of several descriptor arrays, creates a regmap, registers regulators, optionally exposes ACT8600 charger status, and can install a system power-off hook.
- Important configuration lives in large register maps, `act8865_voltage_ranges[]`, the macro-generated `regulator_desc` arrays, and the `active-semi,vsel-high` DT property, which switches ACT8865 DCDC rails from `VSET1` to `VSET2`.
- Dependencies are the regulator core, `regmap`, I2C, DT match data, platform data fallback (`struct act8865_platform_data`), and for ACT8600 the power-supply subsystem.
- Integration role: `act8865_set_mode()`/`get_mode()` encode different bit-5 semantics for DCDC vs LDO rails; suspend-state helpers program PMIC hibernate behavior; ACT8600 gets a small charger-status power-supply device backed by `ACT8600_APCH_STAT`.
- Risks/quirks: `pm_power_off` support is global and first-come-first-served; `act8865_power_off()` spins forever after writing the off bit; ACT8865 “expert registers” are unlocked only at the end of probe; ACT8600 uses a strict regmap access table while ACT8846/ACT8865 do not.
- Study notes: the descriptor macros are the center of the design; the runtime logic mainly handles family selection, mode semantics, and optional side features.

## `sources/bpf-next/drivers/regulator/act8945a-regulator.c`
- Platform regulator driver for the ACT8945A PMIC, using a parent-provided regmap instead of instantiating I2C access locally. It registers 3 DCDCs and 4 LDOs, with alternate DCDC VSET registers selected by `active-semi,vsel-high`.
- Key symbols are `struct act8945a_pmic`, `act8945a_voltage_ranges[]`, the `ACT89xx_REG` descriptor macro, and the suspend/mode helpers. `op_mode[]` caches the last programmed regulator mode per rail.
- Dependencies: parent regmap, regulator core, DT bindings (`active-semi,8945a-regulator.h`), platform bus, and PM ops/shutdown hooks.
- Integration role: `probe()` clones the parent OF node onto the child platform device, registers all regulators, and unlocks expert registers. Suspend and shutdown do not directly disable rails; they program `ACT8945A_SYS_CTRL` so the PMIC reacts on the next `PWRHLD` transition.
- Risks/quirks: `get_mode()` returns the cached `op_mode[]` shadow, not a fresh hardware read, so external changes would be invisible; mode mapping intentionally collapses DT “fixed” and “normal” into `REGULATOR_MODE_NORMAL`.
- Study notes: compared with `act8865-regulator.c`, this driver is much narrower and cleaner because it serves only one PMIC family and relies on a parent MFD-style regmap.

## `sources/bpf-next/drivers/regulator/ad5398.c`
- Minimal current-regulator driver for AD5398/AD5821 over raw I2C word transfers. It exposes a single `REGULATOR_CURRENT` output called `isink`.
- Main symbols are `struct ad5398_chip_info`, `ad5398_calc_current()`, 16-bit BE register read/write helpers, and the current-format descriptor `struct ad5398_current_data_format`.
- Dependencies are I2C, the regulator core, platform/OF init data, and endian helpers; there is no regmap layer and no explicit OF match table, only I2C IDs.
- Integration role: the driver reads the PMIC’s one control word, interprets selector bits as a current limit, and preserves the software power-down bit when changing current. Probe requires regulator init data, from either platform data or `of_get_regulator_init_data()`.
- Risks/quirks: enable state is tied to `AD5398_SW_POWER_DOWN` in the same register as the current selector, so every update must preserve that bit; if init data is absent probe hard-fails; `current_level = 1 << current_bits` implies the selector range is treated as evenly spaced across `[min,max]`.
- Study notes: good example of a very small regulator driver that does not need MFD support or descriptor tables beyond a single regulator.

## `sources/bpf-next/drivers/regulator/adp5055-regulator.c`
- I2C regulator driver for the ADP5055 with three buck channels. It uses regmap, per-regulator OF parsing callbacks, and post-registration firmware programming for global and per-channel behavior.
- Important symbols/configuration: `struct adp5055`, register/field definitions for mode, delay, DVS limits, fast transient, and power-good, plus `adp5055_of_parse_cb()` and `adp5055_parse_fw()`. Each regulator descriptor exposes voltage, active discharge, enable, mode, and ramp-delay control.
- Dependencies are I2C, regmap, regulator core, OF regulator parsing, GPIO consumer support, and bitfield helpers.
- Integration role: per-regulator OF parsing collects enable GPIOs and channel-specific properties; after registration `adp5055_parse_fw()` programs DVS limit registers, software-vs-GPIO enable mode, OCP blanking, fast transient, and power-good masking.
- Risks/quirks visible here: `adi,tset-us` is parsed after regulators are registered, but `ramp_delay_table` is chosen before that, so the property does not currently influence descriptor setup; `adi,dvs-limit-lower-microvolt` is read with `of_property_read_u32()` even though the accepted range is negative, which is suspicious; descriptors are stored in a mutable global array and patched at probe time.
- Study notes: this file mixes regulator registration with one-time device configuration programming, so understanding probe order matters.

## `sources/bpf-next/drivers/regulator/anatop-regulator.c`
- Freescale/NXP ANATOP regulator driver using a syscon-backed regmap and DT-provided register layout. It is generic: the DT node describes where the control bits live and what voltage range they encode.
- Core symbols are `struct anatop_regulator`, `anatop_regmap_*` helpers, and the two ops sets: generic `anatop_rops` and “core” `anatop_core_rops`. Core regulators model enable/disable/bypass by special voltage-selector values (`LDO_POWER_GATE`, `LDO_FET_FULL_ON`).
- Dependencies: syscon/regmap from the parent ANATOP node, OF properties such as `anatop-reg-offset`, voltage-field metadata, optional delay-field metadata, and regulator core helpers.
- Integration role: probe constructs a `regulator_desc` entirely from DT, reads initial selector state for “core” rails, caches selector/bypass state in software, and optionally enables classic enable-bit handling for non-core rails.
- Risks/quirks: the global mutable `anatop_rops` struct is patched in probe when `anatop-enable-bit` exists, which can affect all later instances; several default-selector fallbacks are hardcoded for named rails (`vddpu`, `vddpcie`); bypass and disabled states are tracked partly in software, so consistency with bootloader state matters.
- Study notes: this is a strong example of a DT-described regulator where the driver is mostly an adapter around regulator core regmap helpers plus a few ANATOP-specific state rules.

## `sources/bpf-next/drivers/regulator/arizona-ldo1.c`
- LDO1 regulator driver for Wolfson/Cirrus Arizona and Madera audio codecs. It registers a single supply that often powers the codec’s own `DCVDD`.
- Important symbols are the two `regulator_desc`s (`arizona_ldo1_hc`, `arizona_ldo1`, plus `madera_ldo1`), the default `regulator_init_data` presets, and common setup in `arizona_ldo1_common_init()`.
- Dependencies: parent Arizona/Madera MFD core for `regmap`, platform data or OF child node parsing, optional `wlf,ldoena` GPIO, and the regulator core. Probe is forced synchronous, likely because codec power dependencies are early and tight.
- Integration role: the driver determines whether `DCVDD` is supplied internally or externally by inspecting consumer supply setup and `DCVDD-supply`; it then registers LDO1 with device-specific voltage constraints and publishes the result back to the parent (`external_dcvdd` / `internal_dcvdd` flags).
- Risks/quirks: GPIO acquisition intentionally avoids `devm` because it is taken from the parent device and manually released in `.remove`; high-current variants treat the top selector as a separate “high power” bit rather than a normal voltage code.
- Study notes: the file is less about raw regulator control and more about wiring the codec’s internal-vs-external core supply topology into the regulator framework.

## `sources/bpf-next/drivers/regulator/arizona-micsupp.c`
- Microphone-bias/charge-pump-backed supply driver for Arizona and Madera codecs. It registers `MICVDD` and synchronizes codec DAPM state with regulator enable/bypass state.
- Key pieces are `struct arizona_micsupp`, `arizona_micsupp_check_cp()` work item, the two voltage-range variants (`arizona_micsupp` vs `arizona_micsupp_ext`), and common init that parses an optional `micvdd` child node.
- Dependencies include parent MFD regmap and DAPM context (`snd_soc_dapm_context`), regulator core, OF/platform data, and workqueues.
- Integration role: enable/disable/bypass paths wrap the generic regmap helpers and schedule deferred DAPM synchronization so the “MICSUPP” pin is force-enabled only when charge-pump mode is active and not bypassed.
- Risks/quirks: DAPM state is updated asynchronously via workqueue rather than inline; probe unconditionally clears bypass in hardware to default to regulated mode; parent platform data overrides OF defaults if present.
- Study notes: this driver bridges Linux regulator state and ASoC power-graph state, so its interesting logic is integration with DAPM rather than voltage programming itself.

## `sources/bpf-next/drivers/regulator/as3711-regulator.c`
- Regulator driver for the AMS AS3711 PMIC, registering SD1-4 plus LDO1-8. Most regulator descriptors are generated by macros and backed by regmap helpers.
- Important symbols: `as3711_sd_ops`, `as3711_aldo_ops`, `as3711_dldo_ops`, the SD mode mapping in `as3711_set_mode_sd()`/`get_mode_sd()`, and descriptor macro `AS3711_REG`.
- Dependencies are the AS3711 MFD parent (`struct as3711` and register defines), platform data (`struct as3711_regulator_pdata`), OF regulator matching, and regmap-backed regulator helpers.
- Integration role: DT parsing fills `pdata->init_data[]` using `of_regulator_match()`, then probe registers every regulator against the parent regmap. SD rails share a common control register for FAST/NORMAL/IDLE mode bits.
- Risks/quirks: probe requires platform data even when DT exists; the comment explicitly says StepUp is not exposed because its output depends on another regulator; the mode implementation only covers SD rails.
- Study notes: this is a conventional older Linux PMIC regulator driver: macro-built descriptors, platform-data centric, and thin runtime logic.

## `sources/bpf-next/drivers/regulator/as3722-regulator.c`
- Large regulator driver for the AMS AS3722 PMIC. It dynamically builds `regulator_desc`s for 18 rails, using a lookup table plus DT-provided per-rail options such as external control and LDO3 tracking.
- Key structures are `as3722_reg_lookup[]`, `struct as3722_regulator_config_data`, and `struct as3722_regulators`. Special-case ops exist for LDO0, LDO3, LDO6, SD0/1/6, and SD2-5, with ext-control variants that omit direct enable/disable hooks.
- Dependencies: AS3722 MFD helpers (`as3722_read()`, `as3722_update_bits()`), regulator core regmap helpers, DT parsing via `of_regulator_match()`, and PMIC-specific fuse/control register definitions.
- Integration role: probe parses the parent `regulators` node, builds each descriptor, applies special initialization such as SD0 low-voltage fuse detection, LDO3 tracking mode, and current-limit tables, then registers each rail. If `ams,ext-control` is set, the driver first enables the regulator in hardware and then configures the PMIC’s external-enable routing.
- Risks/quirks: behavior varies substantially per regulator ID, so descriptor construction is easy to misread; `pdev->dev.of_node` is reassigned to the parent regulators node during DT parsing; externally controlled regulators are proactively enabled before their ext-control route is configured.
- Study notes: this is the most dynamically assembled file in the set; understanding it starts with `as3722_reg_lookup[]`, not the probe loop.

## `sources/bpf-next/drivers/regulator/atc260x-regulator.c`
- Regulator driver for Actions Semi ATC2603C and ATC2609A PMICs. It supports multiple descriptor styles: fixed, linear, linear-range, pickable-range, bypass-capable, and switch/bypass/discharge outputs.
- Important symbols are `struct atc260x_regulator_data` for fixed voltage-transition delays, the many descriptor-construction macros for each PMIC family, and the family-specific descriptor arrays `atc2603c_reg[]` / `atc2609a_reg[]`.
- Dependencies: ATC260x MFD core for `ic_type`, `ic_ver`, and `regmap`; regulator core helpers for regular, bypass, pickable-linear-range, and active-discharge operations; DT matching happens through `of_match` fields in descriptors.
- Integration role: probe selects the descriptor array based on PMIC type/version, adjusts per-family voltage timing constants, and registers every regulator. ATC2603C version B replaces only DCDC2 with a different descriptor at runtime.
- Risks/quirks: a few rails are undocumented or fixed/no-op (`LDO8`, `LDO12`) but intentionally exposed; enable semantics vary by rail, including inverted enable for `SWITCHLDO1`; voltage ramp timing is modeled as a constant per family, not per rail/register setting.
- Study notes: this file is almost entirely declarative; the most useful reading path is “ops families” first, then the macro-expanded tables for each PMIC.

## `sources/bpf-next/drivers/regulator/aw37503-regulator.c`
- Simple two-output I2C regulator driver for the AW37503, exposing positive and negative outputs (`VPOS`, `VNEG`) with programmable voltage and optional active discharge.
- Important pieces are `struct aw37503_regulator`, per-rail GPIO parse callback `aw37503_of_parse_cb()`, the descriptor macro `AW37503_REGULATOR_DESC`, and a narrow regmap window that explicitly excludes nonexistent addresses.
- Dependencies: I2C, regmap, regulator core, GPIO consumer API, and OF matching.
- Integration role: voltage selection is register-backed, but enable/disable is handled through optional per-regulator enable GPIOs rather than hardware enable bits. Active-discharge control is mapped to bits in `AW37503_REG_APPS`.
- Risks/quirks: if no enable GPIO exists, `is_enabled()` always reports true and enable/disable become effectively GPIO-only no-ops; the driver tracks GPIO state in software rather than reading back a hardware enable state; probe registers both rails unconditionally.
- Study notes: good example of a hybrid regulator implementation where voltage lives in PMIC registers but power gating is board-specific GPIO wiring.

## `sources/bpf-next/drivers/regulator/axp20x-regulator.c`
- Multi-family regulator driver for many X-Powers PMICs: AXP20x/22x/313A/717/803/806/809/813/15060. It is heavily table-driven, with per-family descriptor arrays plus common helpers for ramp delay, DCDC frequency, work mode, and polyphase handling.
- Important symbols/configuration: descriptor macros (`AXP_DESC*`), family-specific `regulator_desc` arrays, `axp20x_set_dcdc_freq()`, `axp20x_set_dcdc_workmode()`, `axp20x_is_polyphase_slave()`, and the AXP209 LDO3 soft-start quirk in `axp20x_regulator_enable_regmap()`.
- Dependencies are the AXP MFD core (`struct axp20x_dev`, variant IDs, register defines), regmap, regulator core, and DT properties such as `x-powers,dcdc-freq`, `x-powers,dcdc-workmode`, and `x-powers,drive-vbus-en`.
- Integration role: probe chooses the family table from the parent PMIC variant, optionally configures global DCDC frequency, skips regulators that are polyphase slaves, fixes up supply names for internally chained rails based on DT `regulator-name`, and can register an extra `drivevbus` pseudo-regulator on supported parts.
- Risks/quirks: this is a high-complexity compatibility file with many variant-specific exceptions; some regulators are deliberately skipped (`AXP813_FLDO3`, polyphase slaves); DT parsing errors for DCDC frequency are logged but otherwise probe continues; supply-name fixups depend on registration order and DT names read from earlier regulators.
- Study notes: for study, separate the file into three layers: common ops/helpers, per-family descriptor tables, and probe-time family/quirk logic.
