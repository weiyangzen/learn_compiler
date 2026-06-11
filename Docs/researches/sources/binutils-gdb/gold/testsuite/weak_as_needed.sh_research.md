# Research: sources/binutils-gdb/gold/testsuite/weak_as_needed.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_as_needed.sh`
- Purpose: checks weak versioned undefined reference binding with `--as-needed` libraries.
- Deps/role: expects weak undef `bar@v2`, requires `weak_as_needed_c.so` in NEEDED, forbids `weak_as_needed_b.so`. Risk/study: regression against incorrect retention of an intermediate library that first satisfied the weak ref.
