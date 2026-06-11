# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-apollolake.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-apollolake.c`
- Purpose: Apollo Lake-specific wrapper that supplies hard-coded GPIO lookup tables for Simatic IPC LEDs.
- Important symbols/config: `simatic_ipc_led_gpio_table` for six LED GPIOs; `simatic_ipc_led_gpio_table_extra` for two extra control lines; probe/remove delegate to generic GPIO core.
- Dependencies/integration: depends on `apollolake-pinctrl.0` GPIO numbering and the common `simatic_ipc_leds_gpio_probe/remove()` helpers.
- Risks/study notes: all GPIO numbers/polarities are platform literals; `table_extra->dev_id` is mutated at runtime, so the design assumes one relevant device instance.
