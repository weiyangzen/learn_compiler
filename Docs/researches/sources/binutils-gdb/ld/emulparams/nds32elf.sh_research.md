# Research: sources/binutils-gdb/ld/emulparams/nds32elf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/nds32elf.sh`
Purpose: NDS32 embedded ELF configuration. Key config: text start `0x500000`, `_stack` symbol, ELF script/template, extra emulation `nds32elf`, BE/LE format names, page sizes `0x20`, `EMBEDDED=yes`, `COMPILE_IN=no`. Dependencies/integration: uses external linker script files rather than compiled-in ones. Risks/study: `COMPILE_IN=no` is a notable divergence from normal emulations.
