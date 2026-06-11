# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-1-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-1-invalid.s`
Negative test for double-precision ZA tuple reducers `fadd`/`fsub` into `za.d`. It validates rejection of bad row selectors, illegal tuple starts and sizes, wrong `vgx` modifiers, and incorrect element widths. Study note: unlike the `s`-element ZA tests, this file narrows the legal domain to `.d` tuples and `vgx2`/`vgx4` patterns consistent with 64-bit accumulation.
