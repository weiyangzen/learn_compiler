# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/no-fit.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/no-fit.s`
Negative bundle-fitting test: several `.mfb` and `.mlx` bundles intentionally contain instructions that should not fit the declared template or exceed slot count. `_start` and `.explicit` make this purely about the IA-64 bundler’s rejection paths. Risk is diagnostic sensitivity if template rules evolve.
