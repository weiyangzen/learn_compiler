# Research: sources/binutils-gdb/ld/emulparams/elf32bmipn32.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bmipn32.sh`
Purpose: N32 big-endian MIPS IRIX-style configuration. Key config: switches formats to `elf32-nbigmips`, sets shared-text start, common page size, defines IRIX symbols like `__elf_header` and `__program_header_table`, makes rodata writable, `EXTRA_EM_FILE=irix`. Dependencies/integration: extends n32 shared defs with IRIX ABI quirks. Risks/study: writable rodata is explicitly a workaround for IRIX linker/runtime expectations.
