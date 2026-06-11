# Research: sources/bpf-next/arch/mips/bcm47xx/leds.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/leds.c`
Purpose: per-board GPIO LED database and registration. Important symbols: LED descriptor macros, large static `gpio_led` tables, primary/extra pdata, `bcm47xx_leds_register()`. Dependencies: board detection, GPIO LED core, optional default triggers like `"timer"`. Integration: runs during bus-complete init alongside buttons/workarounds. Risks/study notes: some boards require a second LED bank registration (`gpio_led_register_device(0, ...)`); naming/active_low values are all hand-maintained board knowledge.
