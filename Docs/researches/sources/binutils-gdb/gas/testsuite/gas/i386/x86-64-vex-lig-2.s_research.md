# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vex-lig-2.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vex-lig-2.s`
Regression file for VEX non-LIG instructions under `-mavxscalar=256`, mixing `vmovd/vmovq`, insert/extract, `vldmxcsr/vstmxcsr`, and BMI/TBM-style scalar instructions. `_start` and decorators like `{vex3}` and `{store}` are the key symbols/configuration, exercising forced encoding choices and load/store interpretation. Risk: encoding-policy changes can silently flip VEX2/VEX3 or LIG treatment, so this file is about exact encoding paths more than syntax acceptance.
