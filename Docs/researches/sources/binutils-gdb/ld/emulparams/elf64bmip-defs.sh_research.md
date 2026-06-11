# Research: sources/binutils-gdb/ld/emulparams/elf64bmip-defs.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64bmip-defs.sh`
Purpose: 64-bit big-endian MIPS shared defs. Key config: sources n32 defs, sets common page size, rebuilds initial readonly sections to include `.MIPS.options`. Dependencies/integration: base for 64-bit MIPS variants. Risks/study: keeps most MIPS logic inherited from n32 defs, so the layering is easy to miss.
