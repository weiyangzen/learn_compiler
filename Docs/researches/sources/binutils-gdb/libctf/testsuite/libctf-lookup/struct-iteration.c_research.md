# Research: sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-iteration.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-lookup/struct-iteration.c`
- Tests both `ctf_member_iter()` and recursive `ctf_member_next()` on `struct foo_t`, cross-checking `ctf_member_info()` for named members and comparing direct counts against `ctf_member_count()`.
- Integration role is structural-iteration correctness, especially unnamed-member recursion via `CTF_MN_RECURSE`. Risk/study: named unions should not expose inner members unless reached through unnamed recursion.
