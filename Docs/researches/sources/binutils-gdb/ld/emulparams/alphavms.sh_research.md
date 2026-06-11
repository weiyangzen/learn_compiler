# Research: sources/binutils-gdb/ld/emulparams/alphavms.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/alphavms.sh`
Purpose: VMS Alpha configuration. Key config: `SCRIPT_NAME=alphavms`, `OUTPUT_FORMAT="vms-alpha"`, `ARCH=alpha`, `EXTRA_EM_FILE=vms`. Dependencies/integration: VMS-specific extra emulation code is required. Risks/study: another non-ELF path; behavior likely diverges heavily in emulation code.
