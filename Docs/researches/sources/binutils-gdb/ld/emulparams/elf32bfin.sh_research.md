# Research: sources/binutils-gdb/ld/emulparams/elf32bfin.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bfin.sh`
Purpose: Blackfin ELF embedded baseline. Key config: `TEXT_START_ADDR=0`, page sizes, `ARCH=bfin`, shared-script generation, `EMBEDDED=yes`, underscore labels, `EXTRA_EM_FILE=bfin`. Dependencies/integration: base for FDPIC Blackfin variant. Risks/study: minimal baseline; many advanced behaviors come from wrappers.
