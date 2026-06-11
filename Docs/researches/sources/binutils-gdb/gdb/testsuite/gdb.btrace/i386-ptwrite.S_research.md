# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/i386-ptwrite.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i386-ptwrite.S`
Generated 32-bit assembly for PTWRITE tracing. It contains `ptwrite1`, `ptwrite2`, and `main`, each with CFI and rich DWARF including inlined `_ptwrite32` call metadata from `<immintrin.h>`, compiled with `-m32 -mptwrite`. Integration role is architecture-specific validation of PTWRITE decoding and inline-origin debug info; risk is exact dependence on Intel PT-capable toolchains and compiler-emitted DWARF forms.
