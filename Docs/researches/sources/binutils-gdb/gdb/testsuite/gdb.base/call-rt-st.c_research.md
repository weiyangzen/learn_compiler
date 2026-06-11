# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/call-rt-st.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-rt-st.c`
Purpose: complementary inferior-call ABI testcase focused on functions returning structs of many sizes. Important pieces are the returned-struct `print_*` functions, `init_*` helpers, and `loop_count`; integration role is validating how GDB materializes returned aggregates in registers or memory depending on ABI.
