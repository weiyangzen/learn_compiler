# Research: sources/binutils-gdb/libctf/testsuite/libctf-regression/gzrewrite.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/testsuite/libctf-regression/gzrewrite.c`
- Regression test for `ctf_gzwrite()`: verifies deterministic consecutive gzip writes, confirms output changes after adding a new pointer type, reopens the compressed bytes, and checks both new and preexisting type/symbol lookups.
- Dependencies include `zlib`, `ctf_simple_open()`, and on-disk gzip round-tripping. Study note: this exercises the fully compressed stream path, unlike header-only compression used elsewhere.
