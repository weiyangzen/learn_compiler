# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.S`
Optimized assembly/DWARF for recursive self-tailcall analysis. `a` loops over global `i`, uses inline `nop;nop;nop` as a marker, recursively jumps back when `1 <= i <= 10`, and may tailcall `b`; DWARF includes two `DW_TAG_GNU_call_site` entries, one self-tailcall and one call to `b`. Integration role is testing GDB’s handling of self tailcalls and entry-value arguments in recursive/sibling-call optimized code. Study note: labels `.L5`, `.Lfirsttailcall`, and `LVL2` are the anchors to inspect.
