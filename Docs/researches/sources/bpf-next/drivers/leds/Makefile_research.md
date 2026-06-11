# Research: sources/bpf-next/drivers/leds/Makefile

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/Makefile`
- Purpose: build manifest for the LED subsystem, mapping `CONFIG_*` symbols to core objects, platform drivers, helper libraries, and subdirectories.
- Important symbols/configuration: core objects are split cleanly (`led-core.o`, `led-class*.o`, `led-triggers.o`, `led-test.o`); flash, RGB, trigger, blink, and simatic are delegated to subdirectories. `LEDS_EXPRESSWIRE` builds as an always-separate helper library.
- Dependencies/integration: Kconfig decisions resolve here into final object inclusion. `obj-$(CONFIG_LEDS_CLASS_FLASH) += flash/` and `obj-$(CONFIG_LEDS_CLASS_MULTICOLOR) += rgb/` are the main integration edges from feature class to driver families.
- Risks/study notes: the file is intended to stay sorted. Visible integration risk: `obj-$(CONFIG_LEDS_AS3668) += leds-as3668.o` does not match the visible Kconfig symbol name `LEDS_OSRAM_AMS_AS3668`, which would prevent that object from building unless another symbol exists elsewhere.
