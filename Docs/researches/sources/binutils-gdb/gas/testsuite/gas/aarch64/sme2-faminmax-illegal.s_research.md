# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax-illegal.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-faminmax-illegal.s`
Pure negative/illegal test for `famax` and `famin` tuple forms. It categorizes failures by operand mismatch, disallowed types, malformed ranges, spelling/qualifier errors, out-of-range registers, and illegal `movprfx` prefixing; integration-wise it likely pairs with expected diagnostics to lock down both parser and post-parse legality checks. Study note: the `movprfx` cases show these instructions are subject to extra composability restrictions, not just raw syntax checks.
