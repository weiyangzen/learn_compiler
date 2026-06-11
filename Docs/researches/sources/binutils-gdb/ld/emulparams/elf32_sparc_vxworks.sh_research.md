# Research: sources/binutils-gdb/ld/emulparams/elf32_sparc_vxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/elf32_sparc_vxworks.sh`
Purpose: VxWorks SPARC variant. Key config: sources SPARC base, overrides output format, unsets `DATA_PLT`, then sources `vxworks.sh`. Dependencies/integration: inherits VxWorks init/fini/TLS conventions. Risks/study: `unset DATA_PLT` changes PLT/data placement behavior beyond the visible format change.
