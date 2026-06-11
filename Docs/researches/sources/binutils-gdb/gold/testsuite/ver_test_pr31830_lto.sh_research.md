# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr31830_lto.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830_lto.sh`
- Purpose: same oracle as PR31830, but for LTO-generated outputs.
- Deps/role: checks non-default-only `foo@GLIBC_2.2.5`. Risk/study: confirms optimization pipeline does not rewrite symbol version kind.
