# Research: sources/bpf-next/drivers/power/supply/qcom_smbx.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/qcom_smbx.c`
- Purpose: Qualcomm SMB2-family charger driver for PMI8998/PM660-class PMICs, exposing one USB `power_supply` with charger type detection, live USB voltage/current reads through IIO, and watchdog/plug IRQ handling.
- Important symbols/config: `struct smb_chip`; `smb_init_seq[]` is the downstream-derived register script; APSD logic is in `smb_apsd_get_charger_type()` and `smb_status_change_work()`; current encoding uses `CURRENT_SCALE_FACTOR` (25 mA/step).
- Dependencies/integration: parent `regmap`, DT `reg`, IIO channels `usbin_v`/`usbin_i`, battery info from `power_supply_get_battery_info()`, named platform IRQs (`bat-ov`, `usb-plugin`, `usbin-icl-change`, `wdog-bark`), and wake IRQ support.
- Risks: `smb_get_prop_health()` switches on the full `BATTERY_CHARGER_STATUS_2` register value instead of masking, so combined status bits can be misreported as `POWER_SUPPLY_HEALTH_GOOD`; `smb_handle_wdog_bark()` writes `BARK_BITE_WDOG_PET` without adding `chip->base`, unlike most other register accesses, which looks like a real base-offset bug; charger type settling depends on delayed APSD retries and reruns.
- Study notes: the user-visible current limit comes from runtime `ICL_STATUS`, not just the programmed target. Probe also rewrites float voltage from battery info, so DT battery tables materially affect hardware state.
