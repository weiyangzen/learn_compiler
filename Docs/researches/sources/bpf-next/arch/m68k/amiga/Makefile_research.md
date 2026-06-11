# Research: sources/bpf-next/arch/m68k/amiga/Makefile

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/Makefile`
- Purpose: build manifest for Amiga platform support objects.
- Important symbols/config: always builds `config.o amiints.o cia.o chipram.o amisound.o platform.o`; conditionally builds `pcmcia.o` with `CONFIG_AMIGA_PCMCIA`.
- Dependencies/integration: feeds Kbuild recursion under `arch/m68k/amiga/`.
- Risks/study notes: module split shows platform code is spread across IRQ, CIA, sound, memory, and device-registration layers.
