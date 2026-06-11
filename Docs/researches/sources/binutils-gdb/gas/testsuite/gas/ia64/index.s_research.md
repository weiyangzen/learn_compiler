# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/index.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/index.s`
Exercises indexed/register-file syntax on IA-64 using aliases `z == zero == r0`, with loads from `[ar.lc]`, `cpuid[...]`, `b0[...]`, symbolic `xyz[...]`, and rotating register names after `.regstk` / `.rotr`. `_start` contains two similar blocks, before and after rotating-register setup, making this an expression parsing and indexed-register namespace test. Risk is parser ambiguity around symbolic indices and special-register names.
