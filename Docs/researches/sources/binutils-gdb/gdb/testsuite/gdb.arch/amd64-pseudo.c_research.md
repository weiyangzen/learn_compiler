# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo.c`
Exercise for low-byte/word/dword pseudo-register views on amd64. `data[]` is loaded into fixed-register variables (`eax`..`edi`, `r8`..`r15`) via inline asm, then several `nop` breakpoints and write-back asm blocks let tests read/modify partial registers and confirm propagation back to memory. Dependencies are GCC register variables and inline asm. Integration role is strong: it makes register liveness explicit so debugger writes are not optimized away. Risk is compiler sensitivity around fixed-register vars, hence the explicit input/output constraints.
