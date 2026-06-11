# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall.S`
64-bit generated single-tail-call fixture. `foo` tail-jumps to `bar`, and the DWARF explicitly marks the call site as a GNU tail call, which is the actual behavior under test. Integration role is compact validation of tail-call history on x86_64.
