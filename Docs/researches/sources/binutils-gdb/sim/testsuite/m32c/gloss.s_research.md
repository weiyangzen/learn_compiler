# Research: sources/binutils-gdb/sim/testsuite/m32c/gloss.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/m32c/gloss.s`
- Purpose: tiny support routines for the `sample2.x` test, providing simulator-observable `_exit` and `_foo`.
- Important symbols/configuration: both functions write a byte (`1` or `2`) to `0xe0000` and return via `rts`.
- Dependencies/integration: paired with [`sample2.c`](sources/binutils-gdb/sim/testsuite/m32c/sample2.c); comments say this is used by the `sample2.x` build target.
- Risks: no calling-convention checks here; behavior is only visible if simulator models the MMIO address.
- Study notes: this is effectively a linker-side companion stub, not a standalone test.
