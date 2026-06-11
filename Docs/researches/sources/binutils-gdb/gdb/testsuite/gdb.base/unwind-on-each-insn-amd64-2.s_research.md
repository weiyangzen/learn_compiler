# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64-2.s

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64-2.s`
Purpose: hand-written AMD64 assembly variant for per-instruction unwind testing with an unusual `push $.L1; ret` control transfer in `foo`. It provides CFI for `foo`/`bar`, frame setup/teardown, and a call from `bar` to `foo`. Risk/study note: this is ABI/unwinder-specific; the crafted control flow is meant to stress instruction-by-instruction frame reconstruction.
