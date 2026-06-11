# Research: sources/binutils-gdb/ld/emulparams/shelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/shelf.sh`
Purpose: SH ELF embedded baseline. Key config: text start `0x1000`, page size 128, shared scripts, entry `start`, legacy ctor/dtor symbols, stack expression/sentinel with shared-library suppression. Dependencies/integration: base for many SH ELF variants. Risks/study: comment warns sourced by siblings; ctor/dtor names are COFF-compat shims.
