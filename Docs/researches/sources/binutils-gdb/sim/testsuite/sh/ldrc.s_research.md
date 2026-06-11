# Research: sources/binutils-gdb/sim/testsuite/sh/ldrc.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/ldrc.s`
Purpose: tests DSP loop-count register control via `setrc`, `ldrc`, and corresponding `rs`/`re` preservation. Important symbols are labels `lstart`/`lend`, `get_sr` masking of the RC field, and the subtle expectation that `ldrc` sets bit 0 in `re`. Risk: behavior around `re+1` is architecture-specific and easy to regress.
