# Research: sources/binutils-gdb/ld/emulparams/elf_i386_be.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_i386_be.sh`
Purpose: Big-endian-addressed i386 ELF variant. Key config: sources protected-data/weak/call-nop fragments, text start `0x80000000`, shared-script generation, `ALL_TEXT_AFTER_RO`, `EXTRA_EM_FILE="elf-x86"`. Dependencies/integration: niche x86 variant lacking some fragments present in normal i386/x86-64. Risks/study: `EXTRA_EM_FILE` is assigned twice redundantly.
