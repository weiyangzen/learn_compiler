# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/ovlymgr.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/ovlymgr.c`
Implements the runtime overlay manager used by `overlays.c`. Important symbols are external `_ovly_table`/`_novlys`, enum indices `VMA/SIZE/LMA/MAPPED`, `OverlayLoad`, `OverlayUnload`, `ovly_copy`, `_ovly_debug_event`, and optional cache flush in `FlushCache`; integration role is maintaining overlay mapping state and notifying GDB after changes. Risks are platform specificity, raw address copying via `memcpy((void*)dst, ...)`, and dependence on externally provided overlay tables.
