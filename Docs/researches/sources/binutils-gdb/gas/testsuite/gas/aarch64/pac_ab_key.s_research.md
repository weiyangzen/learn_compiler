# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/pac_ab_key.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/pac_ab_key.s`
CFI/PAC frame-annotation test distinguishing A-key (`paciasp`) and B-key (`pacibsp`) usage via `.cfi_b_key_frame` and `.cfi_negate_ra_state`. It ties instruction emission to unwind metadata, which is the main integration risk.
