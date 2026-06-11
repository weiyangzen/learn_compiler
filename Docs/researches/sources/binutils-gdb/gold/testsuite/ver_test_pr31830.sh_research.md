# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr31830.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830.sh`
- Purpose: ensures symbols explicitly marked `foo@GLIBC_2.2.5` stay non-default in both test outputs.
- Deps/role: checks presence of single-`@` and absence of double-`@@`. Risk/study: regression around accidental default-version promotion.
