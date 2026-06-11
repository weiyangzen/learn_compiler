# Research: sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-4b.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-4b.s`
Purpose: inverse side of the compatibility test, with `cortex-m1` / `Tag_CPU_arch=v6-M` and compatibility back to `v4T`. Integration: merged with `4a` to check whether bidirectional compatibility suppresses an otherwise hard arch mismatch; risk is the raw encoded compatibility blob is opaque and easy to mis-edit.
