# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-2.s`
Unwind-table test where the last text section already has unwind info; comment says linker should append a terminating `cantunwind` entry. Integration checks end-of-table synthesis rules. Study note: positioning of `__c6xabi_unwind_cpp_pr3` before `_start` is deliberate to affect section ordering.
