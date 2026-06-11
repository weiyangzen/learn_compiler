# Research: sources/binutils-gdb/gnulib/import/m4/isnanl.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/isnanl.m4`
Purpose: long-double `isnan` detection plus runtime validation over multiple long-double encodings and noncanonical values. Important outputs are `gl_func_isnanl`, `gl_func_isnanl_no_libm`, `HAVE_ISNANL`, `HAVE_ISNANL_IN_LIBC`, `ISNANL_LIBM`; dependencies include endianness, long-double-vs-double detection, host canonicalization, and extensive runtime bit-pattern tests. Integration role: decides whether gnulib needs `isnanl` support code and whether `-lm` is required. Risks/study notes: this is ABI-heavy; correctness depends on exact long-double representation, especially x87 80-bit layouts and MinGW/MSVC divergence.
