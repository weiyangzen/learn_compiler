# Research: sources/binutils-gdb/ld/emulparams/elf32btsmipn32_fbsd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32btsmipn32_fbsd.sh`
Purpose: FreeBSD traditional N32 big-endian MIPS wrapper. Key config: sources `elf32ltsmipn32.sh` and `elf_fbsd.sh`, then overrides to big-endian FreeBSD format names. Dependencies/integration: relies on little-endian trad-n32 base plus output renaming. Risks/study: sourcing the little-endian-named base is non-obvious but works because that file itself sources common trad-n32 logic.
