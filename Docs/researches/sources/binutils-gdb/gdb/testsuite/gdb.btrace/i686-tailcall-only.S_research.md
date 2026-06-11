# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall-only.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall-only.S`
Optimized 32-bit tail-call-only fixture: `bar`, `foo_1`, and `foo` compile into jumps, while `main` calls `foo` and adjusts `%eax`. The DWARF contains `DW_TAG_GNU_call_site` entries with `DW_AT_GNU_tail_call`, which is the real payload for the test. Integration role is validating GDB’s reconstruction of pure tail-call chains; risk is strong coupling to GCC’s optimization/debug conventions.
