# Research: sources/binutils-gdb/ld/emulparams/elf64ppc.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf64ppc.sh`
Purpose: PPC64 ELF configuration. Key config: sources PPC common, `plt_unwind`, and `dt-relr`, sets PPC64 arch, unsets many PPC32 small-data defaults, defines TOC/GOT layout, `.rela.opd`/`.rela.toc*`/`.rela.branch_lt`, complex `.branch_lt` alignment expression, `.opd`, `.toc1`, and places `.got/.toc/.plt` before data. Dependencies/integration: main PPC64 script-policy file. Risks/study: TOC/branch_lt layout math is intricate and backend-coupled; this is one of the more complex emulparams files.
