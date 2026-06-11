# Research: sources/binutils-gdb/ld/emulparams/cskyelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/cskyelf.sh`
Purpose: Embedded C-SKY ELF configuration. Key config: little-endian default, big-endian alternative, page sizes, `TEXT_START_ADDR=0x60000000`, `DATA_ADDR=0x20000000`, default stack/heap/exit symbols, relocation checking, attributes section, `EXTRA_EM_FILE=cskyelf`, `EMBEDDED=yes`, `NOP=0`. Dependencies/integration: script template plus C-SKY-specific extra emulation. Risks/study: fixed simulator-style addresses and explanatory NOP comment are architecture-specific; duplicated `KEEP (*(.csky.attributes))` looks intentional but is worth checking.
