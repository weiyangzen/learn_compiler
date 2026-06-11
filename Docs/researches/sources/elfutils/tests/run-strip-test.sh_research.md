# Research: sources/elfutils/tests/run-strip-test.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-test.sh`
Purpose: base strip regression harness parameterized by `original`, `stripped`, and optional `debugfile`. Important symbols are `debugout`, `cmp` against reference fixtures, `elfcmp --hash-inexact` after `unstrip`, the single-`.shstrtab` check via `readelf -S | grep`, and the post-strip scan that rejects any surviving `.debug_` sections. Integration role is shared coverage for many architecture/fixture wrappers; risk is exact-byte comparison to reference outputs, which is strong for regressions but fragile if tool output is intentionally normalized differently.
