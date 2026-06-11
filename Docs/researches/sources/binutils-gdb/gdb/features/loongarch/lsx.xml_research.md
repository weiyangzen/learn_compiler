# Research: sources/binutils-gdb/gdb/features/loongarch/lsx.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/lsx.xml`
Declarative LSX schema defining 128-bit vector register views and the `lsxv` union. It integrates as the narrower SIMD feature sibling to LASX. Study note: this file cleanly separates packed-type metadata from actual register declarations, making it the better source to inspect when validating debugger vector lane formatting.
