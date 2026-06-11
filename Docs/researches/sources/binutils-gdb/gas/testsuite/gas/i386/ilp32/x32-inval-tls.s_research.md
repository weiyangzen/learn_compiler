# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x32-inval-tls.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x32-inval-tls.s`
Purpose: x32 negative TLS test via inclusion of a shared invalid TLS source. Important symbols/config: `.include "../x86-64-inval-tls.s"`; integration role: reuses common bad-TLS coverage in ILP32 context; risks/study notes: almost all semantics live in the included file, so the local contribution is mode selection by path/location.
