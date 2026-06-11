# Research: sources/binutils-gdb/sim/testsuite/h8300/orb.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/orb.s`
This test focuses on `or.b` and `orc`: immediate-to-register, immediate-to-memory, register-to-register, register-to-memory, and OR into `ccr` and `exr`. Important configuration points are the H8SX-only memory-destination forms and the `h8300s || h8sx` gate for `exr`, validated via `ldc/stc`; the scratch bytes `pre_byte`, `byte_dest`, and `post_byte` support auto-update addressing and same-register alias scenarios. Integration is through `testutils.inc`; notable risks are missing CCR checks for the pure register `or.b` cases and reliance on repeated fixture reinitialization before each memory test.
