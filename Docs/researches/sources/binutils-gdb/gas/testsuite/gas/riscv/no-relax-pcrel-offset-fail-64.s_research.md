# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-pcrel-offset-fail-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-pcrel-offset-fail-64.s`
Purpose: negative PC-relative relocation range test, specifically documented to fail on RV64 while wrapping on RV32. It exercises `%pcrel_hi/%pcrel_lo` around both current-location and label-based boundaries with ±1 overflow adjustments. Integration role is assembler-side pcrel bound checking; risk is XLEN confusion or incorrect high/low pairing at the extremes.
