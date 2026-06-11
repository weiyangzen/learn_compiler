# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-static.s`
Static counterpart of the shared `@GOTFUNCDESC` test. `_start` performs the same GOT lookup sequence, and local `foo` provides a concrete function target. Integration role is checking whether static FDPIC still materializes the expected GOT-function-descriptor relocation pattern. Study note: compare with the shared version to isolate only the final link mode difference.
