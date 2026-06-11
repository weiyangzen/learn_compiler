# Research: sources/binutils-gdb/ld/emulparams/criself.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/criself.sh`
Purpose: Embedded CRIS ELF configuration with many compatibility symbols and startup conventions. Key config: underscore labels, startup section placement, custom `__start` resolution, numerous `__Stext/__Etext/__Sdata/__Edata/__Sbss/__Ebss` symbols, init/fini/ctor/dtor symbol blocks, extra simulator symbols, `NO_SMALL_DATA=yes`. Dependencies/integration: richer script customization for no-MMU ELF targets. Risks/study: many “smuggled” symbol definitions are placed via unconventional variables; there is also an apparent duplicate `CTOR_END` assignment where the second block looks like DTOR end logic.
