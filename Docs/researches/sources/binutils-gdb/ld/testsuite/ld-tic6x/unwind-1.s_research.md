# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-1.s`
C6x unwind-table generation test. `_start` has CFI and `.personalityindex 3`, then a later executable section `.after` with function `__c6xabi_unwind_cpp_pr3` has no unwind info; comment states linker should insert a `cantunwind` entry for sections lacking metadata. Integration is linker synthesis of `.c6xabi.exidx`. Risk/study: this is about table construction across multiple text sections, not stack behavior.
