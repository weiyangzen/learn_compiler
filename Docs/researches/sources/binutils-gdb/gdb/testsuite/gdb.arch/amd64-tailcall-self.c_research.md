# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.c`
Source for the self-tailcall scenario. `a(int q)` inserts inline `nop`s, mutates global `i`, recursively calls `a(i)` when `i` is in `[1,10]`, and calls `b()` if `i == 0`; `c(int)` is a simple helper returning `q+1`. Integration role is to create optimizer-visible recursion and an alternate tail edge. Risk is optimizer-dependent transformation of recursion into loops/jumps, which is why the paired `.S` is the stable artifact.
