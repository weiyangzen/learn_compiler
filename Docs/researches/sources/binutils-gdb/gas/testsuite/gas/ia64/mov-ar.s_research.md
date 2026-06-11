# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/mov-ar.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/mov-ar.s`
Explicit bundle test for moving to boundary application registers (`ar0`, `ar47`, `ar48`, `ar63`, `ar64`, `ar111`, `ar112`, `ar127`) inside `.mfi` bundles. `_start` is only a carrier; the file validates unit compatibility and boundary handling for the AR namespace. Coverage is targeted and useful as a register-range sanity check.
