# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-ctf.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/big-struct-ctf.c`
- Fixture generating extremely large `struct big`/`struct huge` definitions with macros expanding to many 1 MiB members; on small `ptrdiff_t` targets it emits `test_disabled` instead.
- This is purely a stress corpus for CTF size/offset encoding, especially large-structure member tables. Study note: macro density is deliberate to trigger thresholds like large-member encodings.
