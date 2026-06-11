# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-frameptr-vecreg-unwind.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-frameptr-vecreg-unwind.c`
Tests unusual unwind state where the frame pointer is temporarily described as living in `%xmm0` via inline asm and `.cfi_register %%rbp, %%xmm0`. Important symbols are `test_function`, `dummy`, and the `break-here` comment between the fake prologue and pseudo-epilogue. Dependency is GCC inline asm plus CFI directives; integration role is validating GDB’s ability to unwind when CFA/frame state references a vector register instead of a GPR. Risk is compiler sensitivity around clobbers and frame-pointer handling, so the interesting study point is the manual save/restore contract around `%rbp`.
