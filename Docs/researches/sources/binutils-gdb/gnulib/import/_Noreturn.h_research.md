# Research: sources/binutils-gdb/gnulib/import/_Noreturn.h

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/_Noreturn.h`
Purpose: portability shim for `_Noreturn`, selecting a compiler-specific spelling or leaving it empty. It branches across C/C++, GCC/Clang, SunPro C, and MSVC, with an explicit comment that `[[noreturn]]` is disabled because it breaks existing `extern _Noreturn ...` declarations. Integration role is foundational header glue for function declarations across gnulib-imported headers. Risk/study note: behavior depends heavily on compile-mode macros and old compiler quirks, so declaration syntax compatibility matters as much as attribute support.
