# Research: sources/bpf-next/drivers/leds/simatic/Makefile

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/Makefile`
- Purpose: Builds the Simatic LED drivers according to Kconfig selections.
- Important symbols/config: base driver `simatic-ipc-leds.o`; GPIO variants link `simatic-ipc-leds-gpio-core.o` plus a per-platform wrapper.
- Dependencies/integration: reflects the split between direct I/O-port LEDs and GPIO-backed LEDs.
- Risks/study notes: `simatic-ipc-leds-gpio-core.o` is shared by three platform wrappers, so behavioral bugs there affect all GPIO variants.
