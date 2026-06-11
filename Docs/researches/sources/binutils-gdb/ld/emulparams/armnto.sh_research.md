# Research: sources/binutils-gdb/ld/emulparams/armnto.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armnto.sh`
Purpose: QNX Neutrino ARM ELF configuration. Key config: ARM ELF layout with `TEXT_START_ADDR=0x00100000`, shared-script generation, simulator stack, no small data, and `EXTRA_EM_FILE=armelf`. Dependencies/integration: QNX flavor without explicit interpreter path in this snippet. Risks/study: compared with Linux/FreeBSD, this stays more embedded-like (`STACK_ADDR`, `ENTRY=_start`).
