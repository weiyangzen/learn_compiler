# Research: sources/binutils-gdb/ld/emulparams/armelf_vxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/armelf_vxworks.sh`
Purpose: VxWorks ARM ELF configuration. Key config: sources `armelf.sh`, switches format strings to VxWorks, keeps max page size, then sources `vxworks.sh` for init/fini/tls/runtime symbol conventions. Dependencies/integration: combines ARM ELF and VxWorks linker-script policy. Risks/study: VxWorks conventions are mostly injected indirectly from the common fragment.
