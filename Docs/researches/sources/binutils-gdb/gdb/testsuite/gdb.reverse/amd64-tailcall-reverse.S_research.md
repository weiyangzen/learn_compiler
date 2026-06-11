# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.S

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.S`
Hand-preserved compiler output for the tail-call reverse test, including DWARF `.debug_*` sections and `DW_TAG_GNU_call_site` entries marking the jump from `f` to `g` as a tail call. It is ABI/debug-info tooling relevant because the test likely validates reverse stepping and call-site interpretation against exact emitted metadata, not just source behavior.
