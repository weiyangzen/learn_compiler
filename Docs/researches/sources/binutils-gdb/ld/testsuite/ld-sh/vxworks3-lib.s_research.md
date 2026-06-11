# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3-lib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks3-lib.s`
Macro-generated SH library emitting 511 tiny functions `foo\@`. Important configuration is `.macro entry`, `.size foo\@,4`, and `.rept 511`; this mass-produces many callable symbols. Integration role is scale testing of symbol tables, PLT/stub generation, or hash behavior. Risk/study: the unusual `\@` macro serial helps guarantee unique symbol names.
