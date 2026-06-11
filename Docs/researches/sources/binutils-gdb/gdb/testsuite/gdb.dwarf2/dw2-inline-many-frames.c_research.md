# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-many-frames.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-many-frames.c`
This source constructs a deep mixed stack: inline chains `aaa`→`bbb`→`ccc` and `ggg`→`hhh`→`iii`, separated by normal calls `ddd`/`eee`/`fff`/`jjj`/`kkk`. Important configuration is `always_inline` for inline functions, `noinline` for normal functions, many asm labels marking prologues/returns, and volatile `global_var` anchoring execution. Integration role is to test stepping and frame navigation through multiple disjoint inline sequences. Study note: function order is deliberately scrambled to make line-table order nontrivial, so source order cannot be assumed to match call depth.
