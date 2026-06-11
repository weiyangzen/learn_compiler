# Research: sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21ext.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/metafpu21ext.s`
MetaG FPU extension coverage for higher-level/extended floating-point instructions like `ABS`, `MMOVD/MMOVL`, format conversion, fused/multiply-accumulate families, reciprocal/rsqrt, and `ADDRE/MULRE/SUBRE`. Important configuration is the prefix space (`FD`, `FL`, `FQ`, `FI`, `Z`, `A`, etc.) that selects datatype/rounding/variant encodings; risk is that the file depends entirely on correct suffix interpretation and gives no negative tests.
