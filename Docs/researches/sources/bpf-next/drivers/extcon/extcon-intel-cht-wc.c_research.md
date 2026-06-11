# Research: sources/bpf-next/drivers/extcon/extcon-intel-cht-wc.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-intel-cht-wc.c`
- Purpose: Cherry Trail Whiskey Cove PMIC extcon/charger-detect driver with USB role-switch, optional VBUS boost control, and exported `power_supply` charger-type reporting.
- Important symbols: `struct cht_wc_extcon_data`, `cht_wc_extcon_pwrsrc_event()` as the main state machine, `cht_wc_extcon_get_charger()` with up-to-800ms polling of PMIC charger detection, and board-model-specific probe branches using `pmic->cht_wc_model`.
- Integration/deps: parent Intel PMIC regmap, extcon, optional `usb_role_switch`, optional VBUS regulator, and power-supply registration for some models.
- Risks/study notes: the driver only meaningfully reports charger types after SW control is taken over and PHY muxing is managed carefully. It mixes generic PMIC logic with explicit board quirks, so behavior is model-dependent by design. If charger detection fails or times out, it intentionally degrades to SDP.
