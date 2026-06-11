# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-bundle.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-bundle.s`
Purpose: exhaustive bundle-alignment stress test using macros. Important configuration is `.bundle_align_mode 5`, macro generators `offset_insn` and `test_offsets`, fixed-length instruction macros `test_1`..`test_13`, and relaxed branch macros `jmp_*`, `cjmp_*`, `pjmp_*` expanded at every offset 0..31. Integration role is checking GAS bundle-boundary rules and relaxation behavior under alignment constraints; risk/study note: macro expansion is large and opaque, but the structure clearly targets instruction-size stability.
