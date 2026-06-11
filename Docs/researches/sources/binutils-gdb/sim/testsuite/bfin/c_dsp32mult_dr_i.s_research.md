# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_i.s`
**Purpose:** `(IS)` variant of direct-register multiply tests. **Symbols/config:** Replays the base matrix with `(IS)` on every halfword multiply, and expected results collapse heavily to `0x7FFF/0x8000` patterns. **Deps/integration:** Modifier-specific regression in the same instruction family. **Risks/study notes:** Because many outputs saturate to extrema, it is good at catching gross mode errors but weaker at distinguishing subtler arithmetic bugs.
