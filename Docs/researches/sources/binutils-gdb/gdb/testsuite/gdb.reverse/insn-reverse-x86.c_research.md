# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-x86.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-x86.c`
x86/x86_64 instruction-decoding corpus for `rdrand`, `rdseed`, and `rdtscp`, guarded by runtime CPUID feature checks stored in `supports_rdrand`/`supports_rdseed`. The important integration detail is `initialize()` populating those globals before the harness dispatches testcases; risks are CPU feature availability and register-clobber sensitivity.
