# Research: sources/binutils-gdb/gdb/testsuite/lib/dg-add-core-file-count.sh

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/dg-add-core-file-count.sh`
Purpose: post-test helper that counts `*core*` files and injects a summary line into `gdb.sum`. Important symbols/config: portable glob-based counting, `sed -i''` insertion after `=== gdb Summary ===`. Dependencies/role: assumes it is run from `build/gdb/testsuite/` and normally via the Makefile. Risks/study notes: relies on POSIX shell behavior and a `sed -i''` form that is not equally portable across all sed implementations.
