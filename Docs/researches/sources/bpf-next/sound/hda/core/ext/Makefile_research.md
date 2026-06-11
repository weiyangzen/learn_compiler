# Research: sources/bpf-next/sound/hda/core/ext/Makefile

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/ext/Makefile`
Purpose: builds the extended HDA core library.

Important symbols/configuration:
- `snd-hda-ext-core-y := bus.o controller.o stream.o`.
- Built only when `CONFIG_SND_HDA_EXT_CORE` is enabled.

Dependencies:
- Relies on base `snd-hda-core` objects selected by Kconfig.

Integration role:
- Packages multilink/processing-pipeline/decoupled-stream support separately from the base core.

Risks:
- None in file logic; it is pure build wiring.

Study notes:
- Extended core is intentionally small and layered on top of base core primitives.
