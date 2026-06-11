# Research: sources/binutils-gdb/ld/emulparams/elf32frvfd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32frvfd.sh`
Purpose: FR-V FDPIC configuration. Key config: sources `elf32frv.sh`, switches format to FDPIC, unsets stack/embedded/extra emulation, enables shared/PIE, clears GOT symbol setup, and makes `.rofixup` expose begin/end labels. Dependencies/integration: FDPIC overlay on FR-V base. Risks/study: unsetting `EXTRA_EM_FILE` means backend/emulation support path changes materially.
