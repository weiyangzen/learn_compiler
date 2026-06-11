# Research: sources/bpf-next/drivers/leds/leds-wrap.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-wrap.c`
Purpose: PCEngines WRAP LED driver controlling three board GPIO LEDs through the SCx200 GPIO block.

Important symbols/configuration: three static `led_classdev`s (`wrap::power`, `wrap::error`, `wrap::extra`) drive fixed GPIO numbers; all setters are active-low. Module init checks `scx200_gpio_present()`, registers a platform driver, and then creates its own synthetic platform device.

Dependencies/integration: SCx200 GPIO helpers and a manually instantiated platform device named `wrap-led`.

Risks/study notes: this is singleton, board-specific code with global static devices and no DT/ACPI description path. It is essentially a self-contained legacy module wrapper around fixed GPIO numbers.
