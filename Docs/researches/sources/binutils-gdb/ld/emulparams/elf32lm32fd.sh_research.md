# Research: sources/binutils-gdb/ld/emulparams/elf32lm32fd.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32lm32fd.sh`
Purpose: LM32 FDPIC configuration. Key config: sources `elf32lm32.sh`, switches to FDPIC, unsets stack/dynamic-link/embedded, enables shared/PIE, clears GOT symbols, adds `.rofixup` start/end symbols. Dependencies/integration: FDPIC ABI overlay. Risks/study: many mode switches happen through `unset`, so inherited assumptions are deliberately removed.
