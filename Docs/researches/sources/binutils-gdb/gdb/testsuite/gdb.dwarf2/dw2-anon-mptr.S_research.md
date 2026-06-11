# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-anon-mptr.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-anon-mptr.S`
Purpose: crafted DWARF reproducer for a crash involving a method-pointer parameter to an anonymous class/struct. The DIE graph describes class `crash`, an anonymous class `a`, a pointer-to-member representation struct, abstract/origin-linked constructors, and omitted `DW_AT_name` on one class.
Important symbols/configuration: `OFFSET()` macro for relative DIE refs, anonymous class DIE `.Ldie_31`, member-pointer struct at `.Ldie_93`, constructor specification/abstract-origin chain. Dependencies/integration: pure DWARF parser/name-resolution stress test; code addresses are synthetic constants. Risks/study notes: this file intentionally violates normal compiler patterns, so DIE reference integrity is the central invariant.
