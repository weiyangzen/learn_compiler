# Research: sources/binutils-gdb/ld/emulparams/moxiebox.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/moxiebox.sh`
Purpose: Little-endian Moxie generic-box configuration. Key config: generic template, LE output format, text start `0x1000`, stack address `0x400000`, embedded mode. Dependencies/integration: contrast with big-endian ELF Moxie target. Risks/study: template/backend differ from `elf32moxie.sh`.
