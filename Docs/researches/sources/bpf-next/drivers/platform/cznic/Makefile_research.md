# Research: sources/bpf-next/drivers/platform/cznic/Makefile

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/Makefile`
- Purpose: object composition for the Turris Omnia MCU driver and signing-key helper.
- Important symbols/config: `turris-omnia-mcu.o` always includes `...-base.o`; optional objects are added per feature symbol; `turris-signing-key.o` builds independently under `CONFIG_TURRIS_SIGNING_KEY`.
- Dependencies/config: mirrors the Kconfig modularization.
- Integration role: shows that most feature files are linked into one MCU driver rather than loaded as separate modules.
- Risks: helper key type is separate from the MCU core and must be present for keyctl signing support to work.
- Study notes: use this file to reason about which functions in `turris-omnia-mcu.h` need stubbed fallbacks.
