# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-list-children-invalid-grandchild.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-list-children-invalid-grandchild.c`
Negative varobj-child test with `outer` containing `inner*`, and `p_outer` deliberately set to `0` before being made valid. It is designed so child listing must handle an invalid intermediate pointer gracefully; the transition comments mark the two states clearly.
