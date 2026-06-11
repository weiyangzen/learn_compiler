# Research: sources/binutils-gdb/ld/emulparams/armelf_linux_fdpiceabi.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_linux_fdpiceabi.sh`
Purpose: FDPIC EABI ARM Linux configuration. Key config: sources EABI config, switches output formats to FDPIC and adds `.rofixup` list symbols. Dependencies/integration: enables FDPIC-specific reloc/fixup sections on top of EABI. Risks/study: FDPIC changes ABI and loader expectations substantially despite small diff size.
