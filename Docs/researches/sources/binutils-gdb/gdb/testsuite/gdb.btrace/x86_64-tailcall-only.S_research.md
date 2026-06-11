# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall-only.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall-only.S`
64-bit generated multi-hop tail-call fixture with GNU tail-call call-site DIEs and location lists for `answer` in `main`. It is the exact-debug-info counterpart to `tailcall-only.c`, useful when current compiler output must not be trusted to stay stable. Risk is compiler-version-specific DWARF and target-specific optimization.
