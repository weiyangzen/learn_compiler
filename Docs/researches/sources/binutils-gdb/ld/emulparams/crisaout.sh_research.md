# Research: sources/binutils-gdb/ld/emulparams/crisaout.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/crisaout.sh`
Purpose: CRIS a.out embedded/no-MMU configuration. Key config: `SCRIPT_NAME=crisaout`, `OUTPUT_FORMAT="a.out-cris"`, tiny page size, `TEXT_START_ADDR=0`, `ARCH=cris`. Dependencies/integration: old a.out target, not ELF. Risks/study: no shared-library or modern ELF assumptions apply.
