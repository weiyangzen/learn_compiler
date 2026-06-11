# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-core.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-core.c`
- Purpose: Common implementation for Simatic GPIO LED variants; creates a synthetic `leds-gpio` platform device with six named status LEDs.
- Important symbols/config: global `simatic_leds_pdev`; `simatic_ipc_gpio_leds[]` naming scheme (`red:`/`green:` status LEDs); exported `simatic_ipc_leds_gpio_probe()` and `_remove()`.
- Dependencies/integration: uses `gpiod_lookup_table` to map board GPIOs into the generic `leds-gpio` driver; checks `simatic_ipc_platform->devmode` before registering.
- Risks/study notes: `simatic_leds_pdev` is global, so this is effectively single-instance; `simatic_ipc_leds_gpio_remove()` unconditionally removes `table_extra`, which callers sometimes pass as `NULL`, making that interface worth auditing.
