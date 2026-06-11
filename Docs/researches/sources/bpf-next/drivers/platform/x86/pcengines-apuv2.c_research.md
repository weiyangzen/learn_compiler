# Research: sources/bpf-next/drivers/platform/x86/pcengines-apuv2.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/pcengines-apuv2.c`
- Purpose: board-setup driver for PC Engines APU2/APU3/APU4 systems. It does not implement GPIO logic itself; it instantiates GPIO, LED, and polled-key platform devices plus software-node descriptions.
- Important symbols/configuration: `apu2_gpio_regs[]` and `apu2_gpio_names[]` define AMD FCH GPIO mappings; software nodes `apu2_led*`, `apu2_keys_node`, `apu2_front_button_swnode` describe LEDs and the restart button; DMI table maps multiple BIOS naming variants to the same `board_apu2`.
- Dependencies/integration: requires the AMD FCH GPIO driver, `leds-gpio`, and `gpio-keys-polled`; `MODULE_SOFTDEP` asks those providers to load first.
- Risks: all variants reuse one GPIO layout, so any board-specific deviation would break all consumers; software-node registration must succeed before child pdev registration; failure paths manually unwind three platform devices plus node groups.
- Study notes: this file is mostly declarative data plus an init-time “wire-up” routine. The interesting part is how software nodes are used to describe child devices without firmware tables.
