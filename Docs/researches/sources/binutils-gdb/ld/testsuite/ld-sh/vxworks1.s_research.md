# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks1.s`
SH executable-side VxWorks test driver. `__start` calls `_foo`, `_sglobal`, and `_sexternal` by loading their addresses from literal pool entries; it also defines `_sexternal`. Integration is validating how an executable links against the VxWorks-style library object. Risk/study: literal-pool calls here complement the library’s `bsrf`/PLT forms.
