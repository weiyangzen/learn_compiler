# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-5.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-5.s`
Purpose: variant of manual save/restore via `%rax`-aliased stack pointer. Symbols/config: `foo`; allocates 56 bytes, copies `%rsp` to `%rax`, stores `%rbx/%rbp/%r12` via `%rax`, later restores via `%rax/%rsp`. Dependencies/integration: SCFI handling of indirect stack-base aliases. Risks/study: more complex than raw `%rsp`-relative stores because base aliasing is involved.
