# Research: sources/bpf-next/drivers/power/supply/pm8916_lbc.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/pm8916_lbc.c`
- Purpose: PM8916 linear battery charger driver that configures charge voltage/current, exposes a USB charger power-supply, and mirrors VBUS presence onto an extcon device.
- Important symbols: `struct pm8916_lbc_charger`, `pm8916_lbc_charger_configure()`, four base-register slots `LBC_CHGR/BAT_IF/USB/MISC`, and charger property set limited to online plus configurable charge limits.
- Configuration and dependencies: requires parent `regmap`, exactly four `reg` values from firmware, DT properties `qcom,fast-charge-safe-voltage` and `qcom,fast-charge-safe-current`, a named `usb_vbus` IRQ, extcon, and battery-info lookup.
- Integration role: probe validates all four peripheral type IDs, programs safe thresholds, disables charger timeout, registers the power-supply and extcon endpoints, seeds online state from `PM8916_INT_RT_STS`, then applies initial configuration from battery info.
- Behavior: VBUS IRQ updates both `chg->online` and `EXTCON_USB`; writable power-supply support is only for `CONSTANT_CHARGE_CURRENT`, which re-runs the charger configuration path.
- Risks and study notes: probe logs but does not return on some serious conditions (`external charger` detection and DT parse failure), so initialization may continue with bad assumptions; current-limit rounding is suspicious because the clamped temporary value is discarded and raw `charge_current_max` is reused.
