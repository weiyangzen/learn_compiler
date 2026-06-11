# Research: sources/bpf-next/drivers/auxdisplay/Makefile

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/auxdisplay/Makefile`
Purpose: kbuild manifest for auxiliary display drivers. Important symbols/config: direct `obj-$(CONFIG_...)` mappings for `arm-charlcd.o`, core LCD helpers, framebuffer-backed displays, keypad/LCD panel support, and line-display components. Dependencies/integration: mirrors the Kconfig symbols in the same directory and shows which features are standalone versus split across helper/object pairs like `cfag12864b.o cfag12864bfb.o`. Risks: build composition is configuration-driven and depends on Kconfig selects to pull prerequisite common objects. Study notes: `arm-charlcd.o` is only built for `CONFIG_ARM_CHARLCD`, while core helpers like `charlcd.o` and `line-display.o` are shared foundations for other drivers.
