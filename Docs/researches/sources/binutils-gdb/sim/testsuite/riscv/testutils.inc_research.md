# Research: sources/binutils-gdb/sim/testsuite/riscv/testutils.inc

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/riscv/testutils.inc`
Purpose: common RISC-V startup and syscall-output macros. Important symbols are `start` (sets `_start` and `gp` with `norelax`), `pass`, `fail`, and `exit`; it uses Linux-like `ecall` numbers `64` for write and `93` for exit. Risk: `fail` prints `"fail\n"` but then invokes `exit 0`, so status-based failure detection is intentionally or accidentally weaker than output-based detection.
