# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-top.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-top.c`
Similar invalid-pointer setup, but here `func2` actively loads the invalid pointer into `%rsp` and `%rbp` using inline asm, then exposes a global `breakpt` label. Key symbols are `global_invalid_ptr`, `func1`, `func2`, and `make_invalid_ptr`; dependencies are `mmap`, `munmap`, and inline asm. Integration role is testing GDB behavior when the top frame itself has an invalid stack/frame pointer rather than a bad middle-frame unwind rule. Risk is deliberate UB and possible toolchain/runtime sensitivity around clobbering stack/frame registers.
