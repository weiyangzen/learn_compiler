# Research: sources/binutils-gdb/ld/testsuite/ld-undefined/weak-fundef.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-undefined/weak-fundef.s`
Weak undefined function test. It marks `undef_weak_fun` weak and, conditionally by target macro, emits calls/branches/PLT calls to it. Integration distinguishes weak-undefined behavior from strong-undefined diagnostics. Study note: this is the function-side counterpart to weak undefined data tests.
