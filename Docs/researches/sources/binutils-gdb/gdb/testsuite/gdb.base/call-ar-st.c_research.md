# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/call-ar-st.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-ar-st.c`
Purpose: extensive inferior-call ABI testcase emphasizing argument passing for enums, arrays, many small/large structs, and long argument lists. Important content is the large family of `init_*`, `print_*`, and `sum_*` functions plus numerous tagged breakpoint comments; risks/study points are ABI-sensitive struct passing/return conventions and the fact that the program is intentionally verbose to expose many debugger-invoked call shapes.
