# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/collection.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/collection.c`
Purpose: broad trace-collection test over args, locals, register locals, static locals, globals, arrays, strings, arithmetic types, and struct pieces. Important symbols: typedefs `test_struct`/`test_array`, many globals, `args_test_func`, `local_test_func`, `reglocal_test_func`, `statlocal_test_func`, `globals_test_func`, `strings_test_func`. Dependencies/role: fills collectible data with distinct values, calls each test function, then zeros everything so collected traceframes are clearly distinguishable from end-state memory. Risks/study notes: uses classic C declarations and intentionally exercises tricky storage classes.
