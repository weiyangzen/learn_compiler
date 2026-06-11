# Research: sources/binutils-gdb/ld/emulparams/shelf_vxworks.sh

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emulparams/shelf_vxworks.sh`
Purpose: SH VxWorks baseline. Key config: BE/LE VxWorks output names, shared scripts, entry `__start`, `SYMPREFIX=_`, custom GOT definition with `__GLOBAL_OFFSET_TABLE_`, then `vxworks.sh`. Dependencies/integration: base for `shlelf_vxworks.sh`. Risks/study: VxWorks GOT differs from normal SH ELF.
