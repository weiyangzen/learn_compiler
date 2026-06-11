# Research: sources/binutils-gdb/ld/emulparams/elf64bmip.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64bmip.sh`
Purpose: 64-bit big-endian MIPS IRIX-style configuration. Key config: sets 64-bit formats, shared-text start, IRIX `__elf_header`/`__program_header_table`, writable rodata, `EXTRA_EM_FILE=irix`. Dependencies/integration: 64-bit analog of `elf32bmipn32.sh`. Risks/study: rodata writability is again an IRIX compatibility decision.
