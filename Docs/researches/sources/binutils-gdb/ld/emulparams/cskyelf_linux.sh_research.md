# Research: sources/binutils-gdb/ld/emulparams/cskyelf_linux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/cskyelf_linux.sh`
Purpose: Linux C-SKY ELF configuration. Key config: same format/attributes baseline but userland `TEXT_START_ADDR=0x8000`, unsets `EMBEDDED` and `ENTRY`, enables shared/PIE/combreloc generation, `COMMONPAGESIZE`, and bss symbols use `__bss_start__/__bss_end__`. Dependencies/integration: Linuxized variant over the same backend. Risks/study: `GENERATE_SHLIB_SCRIPT` is assigned twice; harmless but a minor maintainability smell.
