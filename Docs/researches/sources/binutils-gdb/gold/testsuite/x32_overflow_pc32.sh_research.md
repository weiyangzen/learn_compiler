# Research: sources/binutils-gdb/gold/testsuite/x32_overflow_pc32.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x32_overflow_pc32.sh`
- Purpose: checks that an x32/x86-64 PC32 relocation overflow is diagnosed.
- Deps/role: greps `x86_64_overflow_pc32.err` for “relocation overflow” in `bar`. Risk/study: filename mismatch in comments/output target is historical; oracle focuses on error text.
