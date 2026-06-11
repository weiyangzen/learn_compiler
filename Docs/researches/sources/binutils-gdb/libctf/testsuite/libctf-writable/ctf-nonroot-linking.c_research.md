# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-linking.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-nonroot-linking.c`
- Verifies that a non-root type remains non-root after linking and archive serialization by scanning dumped type text for the non-root dump sigils.
- Exercises single-input `ctf_link()` as a dedup path, then `ctf_dump(CTF_SECT_TYPE)`. Study note: this is about metadata visibility preservation, not type identity.
