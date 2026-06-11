# Research: sources/bpf-next/drivers/power/reset/keystone-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/keystone-reset.c`
Purpose: TI Keystone restart driver with reset-type and watchdog-mux setup.

Important symbols/config: probe looks up two syscon regmaps/offsets, selects soft vs hard reset from `ti,soft-reset`, clears reset isolation, and programs watchdog reset muxes from `ti,wdt-list`; restart handler re-enables RSCTRL write access and clears the reset bit.

Dependencies/integration: syscon phandle-args, regmap, DT properties, restart sys_off registration.

Risks/study notes: probe performs persistent hardware configuration before any restart is requested; validation of `ti,wdt-list` is strict and can fail after earlier register programming.
