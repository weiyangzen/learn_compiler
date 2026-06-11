# Research: sources/bpf-next/drivers/leds/leds-locomo.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-locomo.c`
Purpose: legacy Locomo LED driver for two fixed LEDs controlled through Locomo register writes. Key functions are `locomoled_brightness_set0/1()` wrapping `locomoled_brightness_set()` with IRQ-disabled register access to `LOCOMO_LPT0/1`. Dependencies are the Locomo bus/driver framework and global fixed `led_classdev` instances. Integration role: minimal hardware glue with predefined names/triggers; risks are old-style global LED instances and arch/platform specificity.
