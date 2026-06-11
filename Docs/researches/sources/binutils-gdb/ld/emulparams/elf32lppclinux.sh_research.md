# Research: sources/binutils-gdb/ld/emulparams/elf32lppclinux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lppclinux.sh`
Purpose: Little-endian Linux PPC32 variant. Key config: sources `elf32lppc.sh`, moves text start to `0x10000000`, unsets some executable/end symbols, discards `.fixup` when relocating, and defines RELRO `.got1/.got2`. Dependencies/integration: Linux userland PPC32 LE specialization. Risks/study: `OTHER_SECTIONS="/DISCARD/ : { *(.fixup) }"` is conditional on relocating and easy to overlook.
