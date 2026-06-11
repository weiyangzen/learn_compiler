# Research: sources/binutils-gdb/gnulib/import/m4/isnand.m4

Source group: `group-000422-6d3855fe900a`
Grouped report: `Docs/researches/groups/group-000422-6d3855fe900a_research.md`

## `sources/binutils-gdb/gnulib/import/m4/isnand.m4`
Purpose: discovers whether `isnan(double)` is usable as `isnand`, in libc or libm. Important macros are `gl_FUNC_ISNAND`, `gl_FUNC_ISNAND_NO_LIBM`, `gl_HAVE_ISNAND_NO_LIBM`, `gl_HAVE_ISNAND_IN_LIBM`, `gl_PREREQ_ISNAND`; outputs include `gl_func_isnand`, `gl_func_isnand_no_libm`, `HAVE_ISNAND`, `HAVE_ISNAND_IN_LIBC`, and `ISNAND_LIBM`. Integration role: feeds `isnan.m4` and decides whether gnulib must provide a replacement expression/function. Risks/study notes: detection relies on builtin or macro expansion rather than symbol lookup, reflecting how math classification is often header-defined.
