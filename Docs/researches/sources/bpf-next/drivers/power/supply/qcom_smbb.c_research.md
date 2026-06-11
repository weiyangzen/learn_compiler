# Research: sources/bpf-next/drivers/power/supply/qcom_smbb.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/qcom_smbb.c`
- Purpose: Qualcomm PM8226/PM8941 SMBB charger driver exposing three `power_supply` devices (`smbb-bif`, `smbb-usbin`, `smbb-dcin`), one USB `extcon`, and an OTG `regulator`.
- Important symbols/config: `struct smbb_charger` is the central state holder; `smbb_charger_attrs[]` maps DT properties and hardware encodings for charge voltage/current limits; `smbb_charger_setup[]` is the post-probe register-init script; status is tracked in a software bitfield (`STATUS_*`) updated from named IRQs.
- Dependencies/integration: uses parent PMIC `regmap`, DT properties such as `reg`, `qcom,disable-dc`, `qcom,jeita-extended-temp-range`, and charger tuning properties; integrates with `power_supply`, `extcon`, and `regulator` subsystems.
- Risks: many charger decisions depend on cached IRQ-derived status rather than fresh register reads; `smbb_bat_temp_handler()` sets `STATUS_BAT_HOT` when hot but does not explicitly clear it when temperature returns OK, so the hot bit can persist until another path overwrites state; register init is revision-filtered by `rev_mask`, so studying the revision encoding is important.
- Study notes: trace probe order carefully: read revision, parse/write attributes, register PSYs/extcon/regulator, prime IRQ state by directly calling handlers, then apply JEITA and init table. The attribute conversion helpers (`*_fn`, `smbb_hw_lookup`) are the key to understanding all DT-to-register translation.
