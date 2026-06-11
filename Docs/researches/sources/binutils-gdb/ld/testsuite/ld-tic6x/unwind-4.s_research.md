# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-4.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-4.s`
More complex unwind test with out-of-line handler data, mergeable table entries, and a final `foo` marked `.cantunwind`. Purpose is to verify entry merging and that output table size can be smaller than the sum of inputs. Integration is advanced `.c6xabi.exidx` linker logic. Study note: comments describe the intended merge behavior directly.
