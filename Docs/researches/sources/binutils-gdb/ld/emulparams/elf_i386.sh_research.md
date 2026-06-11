# Research: sources/binutils-gdb/ld/emulparams/elf_i386.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_i386.sh`
Purpose: Main i386 ELF/Linux-style configuration. Key config: sources many x86 option fragments, sets `OUTPUT_FORMAT="elf32-i386"`, shared/PIE, `SEPARATE_GOTPLT=12`, `.plt.got/.plt.sec`, `.rel.tls`, `ALL_TEXT_AFTER_RO`, and Linux/FreeBSD 32-bit library suffix rules. Dependencies/integration: primary 32-bit x86 ELF emulation with generated CLI feature support. Risks/study: multilib policy includes both Linux and FreeBSD cases.
