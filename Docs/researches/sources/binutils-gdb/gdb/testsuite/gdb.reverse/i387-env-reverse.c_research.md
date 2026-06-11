# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-env-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-env-reverse.c`
x87 environment test: initializes float globals and heap storage, empties the FPU stack, then uses `fsave`, `frstor`, `fstsw`, and constant-loading `fld*` instructions. It is heavily ABI/architecture specific and useful for studying reverse handling of FPU environment versus stack contents.
