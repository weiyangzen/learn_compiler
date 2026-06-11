# Research: sources/bpf-next/drivers/watchdog/wdat_wdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/wdat_wdt.c`
- Purpose: ACPI WDAT watchdog driver that interprets firmware-described instruction sequences instead of hardcoding register operations.
- Important symbols/config: `struct wdat_instruction`, `struct wdat_wdt`, `wdat_wdt_run_action()` dispatcher for `ACPI_WDAT_*` actions, module params `nowayout` and `timeout`, suspend/resume handlers that account for firmware stopping behavior.
- Dependencies/integration: depends on ACPI WDAT table parsing (`acpi_get_table()`), platform resources mapped from the companion platform device, and watchdog core registration via `devm_watchdog_register_device()`.
- Risks: correctness depends on firmware table quality; unsupported address spaces/actions are skipped or rejected; `wdat_wdt_ops` is mutated at probe time to add `get_timeleft`, which is fine but non-const behavior worth noting; countdown unit conversion relies on `timer_period`.
- Study notes: read probe in three phases: table validation, resource matching/mapping, instruction bucketing. `SET_REBOOT`, boot status clearing, and running-state discovery are firmware-driven capabilities, not guaranteed.
