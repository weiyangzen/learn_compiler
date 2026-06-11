# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-corruption.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-corruption.c`
- Regression test for large-struct member offset ordering, gated on whether the compiler already emits sane offsets and whether the target disables the scenario.
- Key helper `offsets_ascending()` iterates members via `ctf_member_next()`. Integration role is validation of big/huge struct encoding as opened from archives/symbol lookup; risk surface is large-offset handling across toolchain boundaries.
