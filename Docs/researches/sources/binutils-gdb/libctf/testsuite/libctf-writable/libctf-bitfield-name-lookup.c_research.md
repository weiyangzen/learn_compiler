# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/libctf-bitfield-name-lookup.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/libctf-bitfield-name-lookup.c`
- Constructs synthetic dicts containing many old-style bitfield variants of `"int"` plus one plain `"int"`, serializes/reopens them, and ensures name lookup resolves to the non-bitfield encoding.
- Integration role is open-time/name-table regression coverage for integer types with same names but differing bit offsets/sizes. Risk/study: heavily exercises dedup/name-lookup ordering rather than runtime semantics.
