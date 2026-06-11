# Research: sources/binutils-gdb/ld/emulparams/mmo.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/mmo.sh`
Purpose: MMIX object format configuration (`mmo`). Key config: `SCRIPT_NAME=mmo`, program/data starts from magic symbols, `OUTPUT_FORMAT=mmo`, relocatable format `elf64-mmix`, `ARCH=mmix`, `EXTRA_EM_FILE=mmo`. Dependencies/integration: non-ELF primary output with ELF as relocatable format. Risks/study: format pairing is unusual.
