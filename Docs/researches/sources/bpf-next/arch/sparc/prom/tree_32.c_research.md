# Research: sources/bpf-next/arch/sparc/prom/tree_32.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/tree_32.c`
Purpose: sparc32 PROM device-tree traversal and property access on top of ROM-vector nodeops. Important symbols: `prom_getchild/sibling`, `prom_getproplen/property/int/intdefault/bool/string`, `prom_searchsiblings`, `prom_nextprop`, `prom_finddevice`, `prom_setprop`, `prom_inst2pkg`. Dependencies/integration: all firmware calls are serialized with `prom_lock` and followed by `restore_current()`. Risks/study notes: `prom_finddevice()` manually parses `name@whichio,addr` path components and matches against `"reg"` entries, making it one of the denser legacy parsers here.
