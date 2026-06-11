# Research: sources/binutils-gdb/ld/emulparams/elf32bfinfd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32bfinfd.sh`
Purpose: Blackfin FDPIC configuration. Key config: sources `elf32bfin.sh`, switches to FDPIC output format, unsets stack/embedded mode, enables shared/PIE, adds `.rofixup`, explicit L1/L2 memory sections at fixed addresses, clears `OTHER_GOT_SYMBOLS`. Dependencies/integration: FDPIC ABI plus fixed memory banking. Risks/study: hard-coded memory addresses must stay synchronized with loader/kernel, as comment notes.
