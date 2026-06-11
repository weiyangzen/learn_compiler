# Research: sources/binutils-gdb/gold/testsuite/gc_tls_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_tls_test.cc`
Purpose: emits a TLS variable for GC testing. Important symbol is `__thread int number;`, with trivial `main()`; integration is that gold should garbage-collect the TLS section when unused. Risk/study: no runtime use means the test is entirely about emitted sections/relocations, not execution.
