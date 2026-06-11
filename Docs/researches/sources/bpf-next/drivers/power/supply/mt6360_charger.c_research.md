# Research: sources/bpf-next/drivers/power/supply/mt6360_charger.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/mt6360_charger.c`
- Purpose: MediaTek MT6360 charger driver that exposes a `POWER_SUPPLY_TYPE_USB` power supply plus an OTG VBUS regulator, backed by parent `regmap` accesses.
- Important symbols: `struct mt6360_chg_info` holds runtime state; `mt6360_chg_range[]` and `linear_range_*()` translate register selectors to uA/uV values; `mt6360_charger_desc` and `mt6360_otg_rdesc` define the class-facing interfaces.
- Configuration and dependencies: relies on a parent MFD `regmap`, named platform IRQs `attach_i` and `chrdet_ext_evt`, and optional DT property `richtek,vinovp-microvolt` defaulting to 6.5 V.
- Integration role: probe initializes charger policy (`vinovp`, BC1.2 disabled, AICR-based input limit, OTG overcurrent), registers the power-supply device, registers the OTG regulator, then kicks initial charger-detect work.
- Interrupt/workflow model: `mt6360_handle_chrdet_ext_evt()` tracks cable presence via `MT6360_CHRDET_EXT_MASK`, toggles BC1.2 enable in hardware, and updates `psy_usb_type`; `mt6360_pmu_attach_i_handler()` reads BC1.2 classification and emits `power_supply_changed()`.
- Risks and study notes: `mt6360_charger_set_mivr()` writes `MT6360_PMU_CHG_CTRL3` while the getter reads `MT6360_PMU_CHG_CTRL6`, which looks like a register mismatch worth verifying; selector helper return values are mostly ignored, so out-of-range requests silently clamp.
