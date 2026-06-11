# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-f7188x.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-f7188x.c`
- Purpose: Nuvoton F7188X-specific wrapper choosing GPIO mappings by Simatic device mode.
- Important symbols/config: `simatic_ipc_led_tables`; separate lookup tables for `SIMATIC_IPC_DEVICE_227G` and `SIMATIC_IPC_DEVICE_BX_59A`; optional extra table only for `227G`.
- Dependencies/integration: fetches platform data with `dev_get_platdata()`, stores selected tables in driver data, then calls the common GPIO probe/remove helpers.
- Risks/study notes: BX-59A has no extra table, so remove again relies on safe handling of `NULL`; platform behavior is entirely table-driven, with no runtime GPIO validation beyond lookup success.
