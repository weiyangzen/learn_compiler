# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-3.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/unwind-3.s`
Multi-section unwind test: `.text` has a function without unwind info, `.before` has unwind info, and `.after` has unwind info on `__c6xabi_unwind_cpp_pr3`. Purpose is verifying how linker orders and inserts unwind entries when unwound and non-unwound sections are interleaved. Risk/study: section names explicitly drive placement.
