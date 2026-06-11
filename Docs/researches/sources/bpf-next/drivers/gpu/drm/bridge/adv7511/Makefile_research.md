# Research: sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Makefile

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Makefile`
- Purpose: build recipe for the ADV7511 family driver.
- Important symbols/configuration: base object `adv7511-y := adv7511_drv.o adv7533.o`; optional additions `adv7511_audio.o` and `adv7511_cec.o` keyed by config symbols.
- Dependencies: the Kconfig entries above.
- Integration role: shows that ADV7533/7535 DSI support is always part of the base driver, while audio/CEC are optional feature slices.
- Risks: none in runtime logic.
- Study notes: the final loadable object is `adv7511.o`.
