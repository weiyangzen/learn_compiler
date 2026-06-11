# Research: sources/bpf-next/drivers/leds/rgb/leds-mt6370-rgb.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-mt6370-rgb.c`
Purpose: MediaTek MT6370/MT6372 RGB indicator driver supporting single sink LEDs, virtual multicolor group LEDs, PWM blinking, and breath patterns.

Important symbols/configuration: `mt6370_priv` carries a parent regmap, per-field `regmap_field`s, chip-specific ranges/pdata selected from vendor ID, and a flexible LED array. Brightness, blink, and pattern operations are split between single-sink and multicolor paths; the multicolor case reserves a virtual index `MT6370_VIRTUAL_MULTICOLOR` and maps child subnodes to physical ISNK channels.

Dependencies/integration: parent platform device must expose a regmap; DT child nodes provide `reg`, `color`, and optionally subnodes for grouped multicolor LEDs. Pattern timing is encoded through linear ranges and raw breath registers.

Risks/study notes: `repeat` is ignored in both single and multicolor pattern programming. Default-state handling is implemented for single sinks via `mt6370_isnk_init_default_state()` but not mirrored in the multicolor registration path, which starts from brightness 0.
