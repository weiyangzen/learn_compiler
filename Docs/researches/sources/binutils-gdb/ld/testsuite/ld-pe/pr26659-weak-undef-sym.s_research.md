# Research: sources/binutils-gdb/ld/testsuite/ld-pe/pr26659-weak-undef-sym.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-pe/pr26659-weak-undef-sym.s`
x86_64 PE function `foo` tests weak undefined calls `bar1/bar2` through `.refptr.*` indirection and null checks. Purpose is correct weak-undef refptr emission and runtime behavior. Study `.linkonce discard` refptr sections.
