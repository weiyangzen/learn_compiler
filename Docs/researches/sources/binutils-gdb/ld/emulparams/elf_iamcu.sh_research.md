# Research: sources/binutils-gdb/ld/emulparams/elf_iamcu.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf_iamcu.sh`
Purpose: Intel MCU ABI ELF configuration. Key config: sources unwind/protected-data/weak/call-nop fragments, uses `OUTPUT_FORMAT="elf32-iamcu"`, shared/PIE, `SEPARATE_GOTPLT=12`, `.plt.got`, `ALL_TEXT_AFTER_RO`, and Linux 32-bit libpath suffix logic. Dependencies/integration: x86-family but with `ARCH=iamcu`. Risks/study: no CET/DT_RELR fragments here, unlike i386/x86-64.
