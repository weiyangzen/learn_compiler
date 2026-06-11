# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_i.s`
**Purpose:** `(IS)` version of the pair multiply tests. **Symbols/config:** Keeps the same pair-issue structure as the baseline but tags the right-hand destination expression with `(IS)`, affecting the entire expected result stream. **Deps/integration:** Modifier-specific regression for pair-form decode and execution. **Risks/study notes:** Comparing this file to `c_dsp32mult_pair.s` is the simplest way to isolate how the modifier changes pair-form results.
