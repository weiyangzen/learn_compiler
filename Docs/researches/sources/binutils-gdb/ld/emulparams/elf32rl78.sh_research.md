# Research: sources/binutils-gdb/ld/emulparams/elf32rl78.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32rl78.sh`
Purpose: RL78 embedded ELF configuration. Key config: text start zero, `ARCH=rl78`, `ELFSIZE=32`, stack expression and sentinel, `__rl78_abs__` symbol unless shared. Dependencies/integration: compact target definition. Risks/study: stack default is disabled in shared-library mode via expression wrapping.
