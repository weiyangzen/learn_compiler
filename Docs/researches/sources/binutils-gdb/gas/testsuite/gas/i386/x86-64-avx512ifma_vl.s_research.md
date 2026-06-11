# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512ifma_vl.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512ifma_vl.s`
Purpose: same IFMA family, but for `AVX512{IFMA,VL}` xmm/ymm widths. Important configuration is width-sensitive coverage of masks, broadcasts (`{1to2}` and `{1to4}`), and disp8 limits that change with vector length. Integration role is verifying VL-specific encoding tables and syntax-mode operand reversal; risk/study note: this file is mainly about width/disp8 matrix coverage, not runtime semantics.
