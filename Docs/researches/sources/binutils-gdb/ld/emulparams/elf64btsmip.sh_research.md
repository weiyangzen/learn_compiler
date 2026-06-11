# Research: sources/binutils-gdb/ld/emulparams/elf64btsmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64btsmip.sh`
Purpose: Traditional 64-bit big-endian MIPS variant. Key config: sources 64-bit defs, switches to traditional format names, adds mips16 and gptab sections, sets `TEXT_START_ADDR="0x120000000"`. Dependencies/integration: trad-ABI MIPS64 specialization. Risks/study: less IRIX-specific than `elf64bmip.sh`.
