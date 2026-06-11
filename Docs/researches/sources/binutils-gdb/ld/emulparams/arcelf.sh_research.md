# Research: sources/binutils-gdb/ld/emulparams/arcelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arcelf.sh`
Purpose: Embedded ARC ELF baseline. Key config: sources endianness helper, sets output format accordingly, `SCRIPT_NAME=elfarc`, entry `__start`, vector-table offset `TEXT_START_ADDR=0x100`, small-data symbols, JLI table, profile-section discard, `EMBEDDED=yes`, shared-script generation. Dependencies/integration: base ARC ELF template input. Risks/study: output format is runtime-selected by shell logic, so build host shell semantics matter.
