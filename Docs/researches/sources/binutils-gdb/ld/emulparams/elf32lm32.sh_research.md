# Research: sources/binutils-gdb/ld/emulparams/elf32lm32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lm32.sh`
Purpose: LM32 embedded ELF configuration. Key config: `ARCH=lm32`, `OUTPUT_FORMAT="elf32-lm32"`, `MAXPAGESIZE=0x1000`, `EMBEDDED=yes`, `TEXT_START_ADDR=0`, `DYNAMIC_LINK=false`, `ALIGNMENT=4`. Dependencies/integration: base for LM32 FDPIC. Risks/study: explicitly non-dynamic by default.
