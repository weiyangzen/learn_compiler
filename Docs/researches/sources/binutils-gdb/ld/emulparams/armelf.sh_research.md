# Research: sources/binutils-gdb/ld/emulparams/armelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf.sh`
Purpose: Base ARM embedded ELF emulation. Key config: little-endian default, ARM glue/vfp veneer sections, `.ARM.extab/.ARM.exidx` handling, shared/PIE generation, embedded stack address, `NO_SMALL_DATA`, `HAVE_NOINIT`, `HAVE_PERSISTENT`, and `EXTRA_EM_FILE=armelf`. Dependencies/integration: central ARM baseline reused by many OS/endian variants. Risks/study: ARM-specific exception sections and veneer sections are core ABI details; several other files only tweak this base.
