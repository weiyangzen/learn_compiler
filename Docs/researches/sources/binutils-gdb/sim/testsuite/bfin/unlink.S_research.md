# Research: sources/binutils-gdb/sim/testsuite/bfin/unlink.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/unlink.S`
Operating-environment single-step style regression for `UNLINK`: sets an exception vector, drops to `_usr`, executes `.byte 0x01, 0xe8` followed by a mutable two-byte immediate, then checks resulting `FP`, `RETS`, and `SP`. The loop self-modifies `.Linsn` and reruns until the encoded immediate wraps to zero, so it is specifically about “unlink with any immediate value” and requires correct instruction fetch, privilege transition, and self-modifying-code synchronization.
