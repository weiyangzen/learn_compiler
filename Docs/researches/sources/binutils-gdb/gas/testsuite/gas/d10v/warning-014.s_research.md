# Research: sources/binutils-gdb/gas/testsuite/gas/d10v/warning-014.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d10v/warning-014.s`
Purpose: non-warning packing example showing `btsti` does not modify `r1`, so pairing with `ld r1,@r2+` or `add r1,r2` should not create a resource conflict warning. Integration role: negative control for warning emission.
