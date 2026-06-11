# Research: sources/binutils-gdb/ld/emulparams/elf32ppclinux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ppclinux.sh`
Purpose: Linux PPC32 variant. Key config: sources `elf32ppc.sh`, moves text start, unsets executable/end symbols, discards `.fixup` on relocating, defines `.got1/.got2` RELRO sections. Dependencies/integration: Linux userland wrapper. Risks/study: same structural pattern as little-endian Linux PPC32.
