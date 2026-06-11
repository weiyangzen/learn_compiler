# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/altivec-abi.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/altivec-abi.c`
Purpose: PowerPC AltiVec ABI testcase for vector argument passing, vector aggregates, and vector returns. Important symbols: many global vector variables, `struct test_vec_struct`, `test4`, `vec_func`, `struct_of_vector_func`, `array_of_vector_func`, and `marker`; comments document expected argument register assignment (`v2`..`v13`) for `vec_func`. Dependencies: `altivec.h` and compiler vector builtins like `vec_add`. Integration role: lets GDB inspect how vector scalars, arrays, and structs are passed and returned under the ABI. Risks/study notes: some computed values are unused because the point is debugger observability, not program output.
