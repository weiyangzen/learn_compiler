# Research: sources/bpf-next/drivers/input/keyboard/imx-sm-bbm-key.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/imx-sm-bbm-key.c`
- Purpose: SCMI/NXP BBM power-key driver that reports a firmware-managed button through the input subsystem.
- Important symbols/config: `struct scmi_imx_bbm` stores protocol handle, notifier, key state, delayed polling work; debounce/repeat via `DEBOUNCE_TIME`/`REPEAT_INTERVAL`; `scmi_imx_bbm_pwrkey_event()` handles wake/resume edge, `scmi_imx_bbm_pwrkey_check_for_events()` polls `button_get()`.
- Dependencies/integration: depends on SCMI IMX BBM protocol ops and event notifier registration (`SCMI_EVENT_IMX_BBM_BUTTON`); uses PM wakeup (`pm_wakeup_event`, `pm_relax`) and standard input `EV_KEY`.
- Risks/study notes: notifier treats any `is_button` event as a press and relies on delayed polling for release; suspend path only flips `suspended` flag, so missed/nonconforming firmware events could leave `keystate` stale.
