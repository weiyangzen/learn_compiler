# Research: sources/binutils-gdb/ld/emulparams/elf32btsmipn32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32btsmipn32.sh`
Purpose: Traditional N32 big-endian MIPS configuration. Key config: sources n32 defs, changes format names, adds mips16 text sections and `.gptab.*` sections. Dependencies/integration: trad-N32 specialization of shared MIPS n32 definitions. Risks/study: much leaner than non-trad n32 file because IRIX extras are absent.
