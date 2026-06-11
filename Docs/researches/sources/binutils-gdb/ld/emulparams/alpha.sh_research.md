# Research: sources/binutils-gdb/ld/emulparams/alpha.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/alpha.sh`
Purpose: ECOFF Alpha configuration. Key config: `SCRIPT_NAME=alpha`, `OUTPUT_FORMAT="ecoff-littlealpha"`, `ARCH=alpha`. Dependencies/integration: very small parameter set for an older binary format family. Risks/study: no ELF/shared-library logic here; consumers must not assume generic ELF features.
