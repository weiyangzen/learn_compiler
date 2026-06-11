# Research: sources/bpf-next/arch/m68k/apollo/Makefile

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/apollo/Makefile`
- Purpose: build manifest for Apollo platform support.
- Important symbols/config: builds `config.o` and `dn_ints.o`.
- Dependencies/integration: Kbuild recursion under `arch/m68k/apollo/`.
- Risks/study notes: minimal split suggests most Apollo support is concentrated in configuration and IRQ setup.
