# Research: sources/binutils-gdb/ld/emulparams/pruelf.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/pruelf.sh`
Purpose: PRU ELF configuration. Key config: `SCRIPT_NAME=pru`, `OUTPUT_FORMAT="elf32-pru"`, common/max page sizes, embedded mode, fixed text/data origins and lengths, `ENTRY=_start`, `EXTRA_EM_FILE=pruelf`. Dependencies/integration: memory-map-driven embedded target. Risks/study: `SCRIPT_NAME` is assigned twice, ending as `pru`.
