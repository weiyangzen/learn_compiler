# Research: sources/binutils-gdb/ld/emulparams/elf32loongarch.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32loongarch.sh`
Purpose: 32-bit LoongArch wrapper. Key config: sources defs, sets `OUTPUT_FORMAT="elf32-loongarch"`, and on Linux sets `LIBPATH_SUFFIX=32` for matching emulations. Dependencies/integration: main LoongArch32 Linux/userland entry. Risks/study: multilib path policy is the only additional logic here.
