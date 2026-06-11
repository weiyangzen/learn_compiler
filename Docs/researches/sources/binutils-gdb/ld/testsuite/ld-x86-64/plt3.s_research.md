# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/plt3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/plt3.s`
Purpose: computes a callable address using `$foo@PLT` plus a RIP-based base, calls it, then writes `"PASS\n"` via Linux syscalls. Integration role is low-level validation that `foo@PLT` is a usable code address in arithmetic. Risk/study note: this avoids libc entirely and uses raw syscall ABI.
