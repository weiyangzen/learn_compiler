# Research: sources/binutils-gdb/gdb/python/py-linetable.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-linetable.c`
- Purpose: exposes source line table data as `gdb.LineTable`, `gdb.LineTableEntry`, and `gdb.LineTableIterator`.
- Important symbols: `linetable_object` stores a Python `gdb.Symtab` wrapper to preserve validity checks; `symtab_to_linetable_object` builds line tables; `ltpy_get_pcs_for_line`, `ltpy_has_line`, `ltpy_get_all_source_lines` are the main query APIs; iterator logic in `ltpy_iter`/`ltpy_iternext` skips internal line `0` markers.
- Dependencies: symtab/linetable APIs, objfile lookup for relocated PCs, Python validity helpers, and generic Python type machinery.
- Integration role: gives Python code structured access to executable source lines and PC mappings without exposing raw linetable internals.
- Risks: all validity is indirect through the backing symtab object; line tables may be absent and raise runtime errors; iteration filters out sentinel/internal entries, so Python does not see the exact raw table.
- Study notes: the tuple-returning `line()` method intentionally supports multiple PCs per source line, which is important when studying optimized or duplicated code regions.
