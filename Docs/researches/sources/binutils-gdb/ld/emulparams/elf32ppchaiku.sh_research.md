# Research: sources/binutils-gdb/ld/emulparams/elf32ppchaiku.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32ppchaiku.sh`
Purpose: Haiku PPC32 variant. Key config: sources `elf32ppc.sh` and `elf_haiku.sh`, sets `TEXT_START_ADDR=0x200000`, `MAXPAGESIZE=0x1000`, clears `BSS_PLT` and `LIBPATH_SUFFIX`. Dependencies/integration: Haiku runtime loader plus PPC32 layout tweaks. Risks/study: explicit `LIBPATH_SUFFIX=` prevents inherited multilib rules.
