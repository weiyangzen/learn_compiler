# Research: sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-compressed.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-writable/ctf-compressed.c`
- Writable-linking test that forces archive creation by linking conflicting integer types, writes the result with a low threshold, reopens it, and dumps headers looking for `CTF_F_COMPRESS`.
- Important APIs: `ctf_link_add_ctf()`, `ctf_link()`, `ctf_link_write()`, `ctf_arc_bufopen()`, `ctf_dump()`. Study note: this checks both “archive members get serialized” and “compression threshold is respected”.
