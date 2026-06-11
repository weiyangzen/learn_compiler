# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/eh-relocs.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/eh-relocs.s`
Purpose: unwind/relocation interaction test. `_func1` uses `lla a1,_func2` inside a CFI-marked function, so GAS must emit both PC-relative address materialization and unwind data cleanly. Risk is EH frame relocations or symbol references being malformed when mixed with prologue directives.
