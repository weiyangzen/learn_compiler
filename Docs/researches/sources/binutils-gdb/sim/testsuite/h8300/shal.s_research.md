# Research: sources/binutils-gdb/sim/testsuite/h8300/shal.s

Source group: `group-000662-dbbe3d1d868d`
Grouped report: `Docs/researches/groups/group-000662-dbbe3d1d868d_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/shal.s`
This is a register-only arithmetic-left shift suite for H8S/H8SX, covering byte/word/long and 1-bit vs `#2` counts. Important details are the expected transformed `0xa5...` patterns and the commented opcode hints; unlike the rotate files, overflow checks are explicitly marked `FIXME` and commented out, so the current assertions mostly validate carry, sign, and result data. Its integration role is basic ALU-shift regression, with the main risks being incomplete `V`-flag coverage and no memory-form testing.
