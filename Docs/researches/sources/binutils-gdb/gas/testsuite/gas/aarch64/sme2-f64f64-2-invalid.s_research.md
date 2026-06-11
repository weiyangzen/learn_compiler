# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-2-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-f64f64-2-invalid.s`
Negative test for double-precision `fmla` into `za.d`. It rejects bad ZA selectors, invalid tuple sizes, illegal lane indices like `z0.d[2]`, wrong `vgx` modifiers, and malformed tuple/tuple fused forms. Study note: the lane-index failures reveal the scalar-lane forms only admit the architecturally defined sublane range for `.d`.
