# Research: sources/binutils-gdb/ld/emulparams/arclinux.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/arclinux.sh`
Purpose: Linux ARC ELF configuration. Key config: endianness-based output, userland addresses/pagesizes, shared/PIE/combreloc generation, discard profiling sections, `NO_SMALL_DATA=yes`, `SEPARATE_GOTPLT=4`. Dependencies/integration: adds Linux-style shared linking over the ARC baseline. Risks/study: unlike embedded ARC, this removes embedded assumptions and enables RELRO-supporting layout.
