# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x32-tls.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x32-tls.s`
Purpose: positive x32 TLS relocation test for `@gottpoff` and `@tlsdesc` with RIP-relative addressing. Important symbols/config: `_start`, global TLS object `foo` in `.tdata`, `.align 4`, `.size 4`; integration role: validates accepted TLS model relocations and register-width combinations in x32 mode; risks/study notes: the distinction between destination register size and relocation syntax is the key ABI detail here.
