# Research: sources/binutils-gdb/ld/emulparams/elf64loongarch.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64loongarch.sh`
Purpose: 64-bit LoongArch wrapper. Key config: sources defs and `dt-relr.sh`, sets `OUTPUT_FORMAT="elf64-loongarch"`, and Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: main LoongArch64 Linux-capable entry, with DT_RELR support enabled explicitly. Risks/study: unlike 32-bit LoongArch defs, DT_RELR is added here.
