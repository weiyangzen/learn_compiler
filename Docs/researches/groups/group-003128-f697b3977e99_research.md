## `sources/bpf-next/drivers/regulator/mt6359-regulator.c`
- Purpose: MediaTek MT6359/MT6359P PMIC regulator driver. It registers a large table of bucks/LDOs/fixed rails and maps Linux regulator operations onto PMIC register fields via `regmap`.
- Important symbols: `struct mt6359_regulator_info` extends `regulator_desc` with status/mode registers; macro families `MT6359_BUCK`, `MT6359_LDO_LINEAR`, `MT6359_LDO`, `MT6359_REG_FIXED`, `MT6359P_LDO1` generate descriptor entries; `mt6359_regulators[]` and `mt6359p_regulators[]` are the variant-specific inventories.
- Mode/voltage handling: `mt6359_map_mode()` maps PMIC modes to regulator core modes; `mt6359_regulator_get_mode()`/`_set_mode()` combine FCCM/PWM and LP bits; MT6359P `VEMC` is special and uses `mt6359p_vemc_{set,get}_voltage_sel()` with TMA unlock and trap-dependent selector banks.
- Dependencies/integration: depends on the MT6397 MFD parent for `struct mt6397_chip` and shared `regmap`; register definitions come from both `mt6359` and `mt6359p` headers; probe selects the descriptor table by reading `MT6359P_HWCID`.
- Risks: mode getters return negative errors through an unsigned API; `mt6359_regulator_set_mode()` uses `curr_mode` without separately validating read failure; large macro-generated tables make variant drift easy to miss; sparse voltage tables include `0` holes, so selector/value mismatches need careful DT usage.
- Study notes: the main logic is table-driven; the only truly custom behavior is status readback, buck mode transitions, and MT6359P `VEMC` trap handling.

## `sources/bpf-next/drivers/regulator/mt6360-regulator.c`
- Purpose: regulator driver for MT6360, covering two bucks and six LDOs with mode control, status reporting, linear voltage ranges, and named fault IRQs.
- Important symbols: `struct mt6360_regulator_desc` wraps `regulator_desc` with mode/state registers plus an IRQ table; `MT6360_REGULATOR_DESC(...)` builds each regulator entry in `mt6360_regulator_descs[]`; `buck*_irq_tbls` and `ldo*_irq_tbls` map PMIC IRQ names to notifier handlers.
- Voltage/mode model: bucks use `buck_vout_ranges`; LDOs use three different `linear_range` tables; `mt6360_regulator_set_mode()` maps Linux `NORMAL/IDLE/STANDBY` to `MT6360_OPMODE_*`; `mt6360_regulator_get_status()` reads a dedicated state bit instead of enable state.
- Dependencies/integration: platform child of an MFD device; obtains parent `regmap` with `dev_get_regmap()`, registers each regulator, then binds per-regulator IRQs using `platform_get_irq_byname()`. DT match names are `"buck1"`, `"ldo6"`, etc., under a singular `"regulator"` container.
- Risks: IRQ registration is mandatory per descriptor and will fail probe if any named IRQ is missing; `config.driver_data` points to the shared `mt6360_regulator_data`, but mode/status helpers cast `rdev->desc` instead, so the design assumes descriptors remain static and authoritative.
- Study notes: this file is a compact example of descriptor-wrapping plus notifier-only fault signaling; there is no custom enable path, only custom mode/status/IRQ logic.

## `sources/bpf-next/drivers/regulator/mt6363-regulator.c`
- Purpose: full-featured MediaTek MT6363 PMIC regulator driver over SPMI, with bucks, linear LDOs, pickable-range LDOs, load-based operating mode switching, and optional over-current protection IRQ enablement.
- Important symbols: `struct mt6363_regulator_info` adds LP/FCCM registers, load-threshold state, saved operating-mode programming, delayed OC re-enable work, and mapped IRQ numbers; macro families `MT6363_BUCK`, `MT6363_LDO_L*`, `MT6363_LDO_VT` populate `mt6363_regulators[]`.
- Custom behavior: enable/disable for many bucks uses set/clear shadow registers (`EN_SET_OFFSET`, `EN_CLR_OFFSET`); `mt6363_regulator_set_mode()` handles FCCM unlock, LP exit delays, and unsupported FAST mode for some rails; `mt6363_regulator_set_load()` rewrites op-mode registers based on `lp_imax_uA`; `mt6363_vemc_set/get_voltage_sel()` and `mt6363_va15_set_voltage_sel()` implement trap/unlock/auxiliary-write special cases.
- Dependencies/integration: probe creates a child SPMI regmap with `devm_regmap_init_spmi_ext()`, wakes the PMIC with an initial read, resolves PMIC-internal hardware IRQs through the parent IRQ domain, then registers each regulator and backs up original op-mode settings when load-based switching is supported.
- Risks: the VEMC selector logic is subtle and worth auditing closely; it mixes linear-range indexing, trap-dependent selector fields, and manual unlock/relock. The file mutates global `mt6363_regulators[]` state at probe time by storing `virq`, delayed work, and backup registers, so concurrent multi-device use would rely on “one PMIC instance” assumptions.
- Study notes: this is one of the richer regulator drivers in the set. The key areas are SPMI regmap creation, operation-mode backup/restore, and the OC IRQ flow (`mt6363_set_ocp()` -> `mt6363_oc_isr()` -> delayed re-enable).

## `sources/bpf-next/drivers/regulator/mt6370-regulator.c`
- Purpose: MT6370 regulator driver for a DSV boost rail, positive/negative display bias outputs, and a vibrator LDO, with error-flag reporting and optional external enable GPIO control for DSV outputs.
- Important symbols: `struct mt6370_priv` owns `regmap`, registered `rdev`s, and `use_external_ctrl`; regulator descriptors in `mt6370_regulator_descs[]` define voltage ranges, ramp tables, bypass/active-discharge bits, and DT parse callbacks.
- Custom behavior: `mt6370_get_error_flags()` interprets different event bits depending on regulator ID; `mt6370_of_parse_cb()` looks for an `"enable"` GPIO and flips DB external-control mode only when all DSV rails are using external control; IRQ handlers map short-circuit/current faults to regulator notifier events.
- Dependencies/integration: child of an MFD-like parent exposing a `regmap`; probe registers all regulators, stores each `rdev`, then binds named platform IRQs such as `"db_vpos_scp"` and `"ldo_oc"`.
- Risks: DSV external-control behavior depends on parse order and both DSV rails participating; `cfg.regmap` is not set explicitly during registration, so integration relies on regulator-core/device-side regmap discovery conventions rather than an explicit handoff.
- Study notes: compared with other MediaTek drivers this one is small and IRQ-centric. The interesting pieces are DT-driven external enable semantics and the per-rail error-flag translation.

## `sources/bpf-next/drivers/regulator/mt6380-regulator.c`
- Purpose: MT6380 PMIC regulator driver for three bucks and five LDO/fixed rails, exposing voltage selection and simple AUTO/PWM mode switching.
- Important symbols: `struct mt6380_regulator_info` adds `vselon_reg` and mode register metadata around `regulator_desc`; macro families `MT6380_BUCK`, `MT6380_LDO`, `MT6380_REG_FIXED` populate `mt6380_regulators[]`.
- Voltage/mode model: bucks use `linear_range` tables, LDOs use small voltage tables, fixed rails use one voltage; `mt6380_regulator_set_mode()`/`_get_mode()` only support `REGULATOR_MODE_NORMAL` and `REGULATOR_MODE_FAST`.
- Dependencies/integration: gets a parent `regmap` via `dev_get_regmap()`, registers each descriptor directly, and binds through both platform IDs and OF compatible `"mediatek,mt6380-regulator"`.
- Risks: `vselon_reg` is stored but unused in this file, suggesting missing or future hardware-control support; descriptors do not provide `of_map_mode`, so DT mode properties parsed by generic OF helpers cannot be translated here.
- Study notes: mostly a straightforward table-driven driver; the long register define block is wider than the subset actually consumed by regulator registration.

## `sources/bpf-next/drivers/regulator/mt6397-regulator.c`
- Purpose: MT6397 PMIC regulator driver for several bucks, fixed rails, and table-based LDOs, with chip-revision-dependent voltage table selection and dynamic buck voltage-register selection.
- Important symbols: `struct mt6397_regulator_info` tracks status query bit, alternate buck VSEL register (`vselon_reg`), VSEL control register, and buck mode register; macros `MT6397_BUCK`, `MT6397_LDO`, `MT6397_REG_FIXED` build `mt6397_regulators[]`.
- Custom behavior: `mt6397_set_buck_vosel_reg()` checks per-buck control bits and swaps `desc.vsel_reg` to the “ON” register when hardware says that bank is active; probe reads `MT6397_CID` and switches `VGP2` to `ldo_volt_table5_v2` for revision `MT6397_REGULATOR_ID91`.
- Dependencies/integration: depends on the `mt6397` MFD parent and register headers; uses `regmap` from `struct mt6397_chip`; provides `of_map_mode` only for bucks.
- Risks: probe mutates the global static descriptor array (`desc.vsel_reg`, `desc.volt_table`), which is fine for a singleton PMIC but would be fragile if multiple instances or variant mixes were ever present; `get_status()` reads the enable register and interprets a separate query bit from the same register block.
- Study notes: the notable pattern is “descriptor patch-up before registration,” first for active VSEL bank selection and then for revision-specific voltage-table quirks.

## `sources/bpf-next/drivers/regulator/mtk-dvfsrc-regulator.c`
- Purpose: virtual regulator driver exposing DVFSRC-managed voltage levels as regulator devices. It does not touch PMIC registers directly; it forwards selector changes/queries to the MediaTek DVFS resource controller.
- Important symbols: `enum dvfsrc_regulator_id` defines `VCORE` and optional `VSCP`; `dvfsrc_get_cmd()` maps regulator IDs to `enum mtk_dvfsrc_cmd`; `MTK_DVFSRC_VREG` builds minimal `regulator_desc`s backed by voltage tables.
- SoC configuration: per-compatible voltage tables and descriptor sets are provided through `struct dvfsrc_regulator_pdata` for `mt6873`, `mt6893`, `mt8183`, `mt8195`, and `mt8196`.
- Dependencies/integration: depends on `<linux/soc/mediatek/dvfsrc.h>` and on a parent/ancestor device topology where the regulator device’s grandparent is the DVFSRC device used by `mtk_dvfsrc_send_request()` and `mtk_dvfsrc_query_info()`.
- Risks: selectors are DVFSRC performance levels, not raw voltages, so the voltage table and firmware/controller semantics must stay aligned; there are no enable/status/mode operations, only selector-based control.
- Study notes: this is a “control-plane adapter” rather than a hardware regulator driver. The main thing to study is the device-parent walk and per-SoC descriptor data.

## `sources/bpf-next/drivers/regulator/of_regulator.c`
- Purpose: generic regulator-framework OF helpers. It parses regulator constraints/init data from DT, matches regulator child nodes to driver-supplied tables, resolves supply links, validates coupling metadata, and supports bulk regulator acquisition.
- Important symbols: `of_get_regulation_constraints()` is the core parser; `of_regulator_match()` handles multi-child matching; `regulator_of_get_init_data()` bridges a `regulator_desc` to its DT node and optional driver parse callback; `of_regulator_dev_lookup()` and `_of_regulator_get()` resolve providers by supply phandles.
- Parsed configuration: min/max voltage/current, current limit, power budget, on/off policy, active discharge, ramp/settling times, initial/allowed modes through `desc->of_map_mode`, protection limits, suspend states, coupled-regulator spread data, and over-current protection enablement.
- Dependencies/integration: tightly coupled to regulator core internals (`internal.h`, `regulator_class`, `_regulator_get_common*`); drivers use these helpers indirectly when registering descriptors with `of_match`, `regulators_node`, and optional `of_parse_cb`.
- Risks: `fill_limit()` treats value `1` as “enable default limit” rather than a literal numeric threshold; matching prefers deprecated `regulator-compatible` over node name; coupling validation is strict about mutual links and equal `max_spread`; `of_regulator_match()` stops on the first parse failure and clears all partial matches.
- Study notes: this file explains how driver descriptors and DT schemas interact. If a driver sets `of_map_mode`, `regulators_node`, or `of_parse_cb`, the behavior here is what makes those fields matter.

## `sources/bpf-next/drivers/regulator/palmas-regulator.c`
- Purpose: large TI Palmas/TPS65917 PMIC regulator driver covering SMPS rails, LDOs, and external resource enables, with extensive DT-to-platform-data translation and hardware sleep/external-request configuration.
- Important symbols: `palmas_generic_regs_info[]` and `tps65917_regs_info[]` define per-rail register locations; `palmas_*_registration()` and `tps65917_*_registration()` build descriptors at runtime; `palmas_dt_to_pdata()` uses `of_regulator_match()` plus TI-specific properties such as `ti,warm-reset`, `ti,roof-floor`, `ti,mode-sleep`, and `ti,enable-ldo8-tracking`.
- Custom behavior: SMPS mode is tracked in software (`pmic->current_reg_mode`) so enable values can preserve the chosen active mode; ramp delay comes from hardware TSTEP fields; LDO8 tracking mode rewrites voltage interpretation; external request/sleep control is configured through requestor tables and `palmas_ext_control_req_config()`.
- Dependencies/integration: deeply tied to the Palmas MFD core, multiple register bases, and per-chip driver-data tables. The probe path identifies SMPS slaving (`smps123`, `smps457`), builds runtime descriptors in `pmic->desc[]`, and registers only the rails available for the detected configuration.
- Risks: probe mutates global driver-data structures for some compatibles, notably the TPS659038 `REGEN2` address and `has_regen3`, so multi-instance or mixed-compatible scenarios would be fragile; much behavior depends on platform/DT init structs being correct before registration.
- Study notes: this is a runtime-descriptor-construction driver rather than a static table driver. Focus on the split between DT parsing, per-family driver-data, and the separate SMPS/LDO/ext-reg init flows.

## `sources/bpf-next/drivers/regulator/pbias-regulator.c`
- Purpose: simple syscon-backed regulator driver for TI PBIAS controls used by MMC/SIM I/O domains on OMAP/DRA platforms.
- Important symbols: `struct pbias_reg_info` defines enable bits, voltage-mode bits, fixed enable timing, and voltage tables; `pbias_matches[]` maps DT child names to those static definitions; `pbias_of_data` supplies per-compatible syscon register offsets.
- Voltage/control model: only two-state table-based voltage selection is supported, using the same syscon register offset for both `vsel_reg` and `enable_reg`; descriptor fields are populated dynamically in probe from the matched `pbias_reg_info`.
- Dependencies/integration: depends on DT child matching through `of_regulator_match()` and a `syscon` phandle; can fall back to a legacy MMIO resource-derived offset when no compatible-specific data is provided.
- Risks: the legacy resource fallback is explicitly deprecated with a warning; `pbias_matches[]` is static shared state and relies on `of_regulator_match()` reinitializing match entries each probe; the implementation assumes one register offset controls all matched child regulators for a given instance.
- Study notes: this is a good minimal example of dynamic descriptor creation from a small DT match table plus syscon-backed regmap access.

## `sources/bpf-next/drivers/regulator/pca9450-regulator.c`
- Purpose: NXP PCA9450-family PMIC regulator driver over I2C, supporting multiple chip variants, DVS-capable bucks, LDOs, interrupt logging, restart handling, and DT-driven PMIC power/reset policy programming.
- Important symbols: `struct pca9450_regulator_desc` embeds `regulator_desc` plus `pc9450_dvs_config`; variant descriptor arrays `pca9450a_regulators[]`, `pca9450bc_regulators[]`, and `pca9451a_regulators[]` define the rail inventory; `pca9450_set_dvs_levels()` parses `nxp,dvs-run-voltage` and `nxp,dvs-standby-voltage`.
- Custom behavior: buck mode maps AUTO/PWM through `pca9450_map_mode()` and `pca9450_buck_{set,get}_mode()`; LDO5 reads/writes either `_H` or `_L` control register depending on `sd-vsel` GPIO state or `nxp,sd-vsel-fixed-low`; probe clears `BUCK123_PRESET_EN` so DVS registers take effect.
- Dependencies/integration: uses `regmap` over I2C, optional IRQ, optional GPIO for LDO5 SD_VSEL sensing, and a restart sys-off handler that writes the PMIC reset command. DT also configures watchdog/reset/debounce/power-step behavior in `pca9450_of_init()`.
- Risks: DT property parsing is strict and returns `-EINVAL` for unsupported numeric values; one property name stands out as `npx,pmic-rst-b-debounce-ms` while neighboring properties use `nxp,...`, which is worth checking against bindings; fault IRQs only log warnings and do not propagate regulator notifier events.
- Study notes: the most interesting pieces are variant selection by device ID nibble, per-buck DVS programming via `of_parse_cb`, and the LDO5 dual-register selection logic.

## `sources/bpf-next/drivers/regulator/pcap-regulator.c`
- Purpose: regulator driver for Motorola PCAP2, exposing table-based voltage rails and switchers through parent `ezx_pcap` register helpers.
- Important symbols: voltage tables `V1_table` through `SW2_table`; `struct pcap_regulator` encodes per-rail register/bit positions for enable, selector, standby, and low-power fields; `vreg_table[]` is the hardware map; `pcap_regulators[]` is the exported descriptor array.
- Control model: selectors are encoded directly into register bitfields via `pcap_regulator_{set,get}_voltage_sel()`; enable/disable/is_enabled operate on single bits with `ezx_pcap_set_bits()` and `ezx_pcap_read()`. Some rails have `NA` markers where certain controls are unsupported.
- Dependencies/integration: child platform devices are expected to be instantiated one regulator at a time, with `pdev->id` indexing `pcap_regulators[]`; the parent provides the `ezx_pcap_*` accessors and optional platform init data.
- Risks: no OF integration is visible here; unsupported controls return `-EINVAL` at runtime rather than being hidden from the ops table; some standby/low-power metadata exists in `vreg_table[]` but is not used by the regulator ops exported in this file.
- Study notes: this is a compact legacy-style driver. The design is almost entirely “descriptor + bit-position table,” with no notifier, IRQ, or DT parsing logic.
