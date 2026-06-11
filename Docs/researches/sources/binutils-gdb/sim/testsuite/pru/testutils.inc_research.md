# Research: sources/binutils-gdb/sim/testsuite/pru/testutils.inc

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/testutils.inc`
Purpose: common PRU test harness. Important macros are `start` (defines `_start`, `__pass`, `__fail`, inline data strings, and `__main_test` entry), syscall-style helpers `system_call`, `write`, `exit`, and comparison helper `qbne32`; integration-wise every PRU test `.include`s this file and relies on its `halt`-based libgloss syscall convention. Risks/study: the harness is architecture-specific ABI glue, so any simulator/harness mismatch in syscall numbers or DRAM/VMA assumptions will invalidate many tests at once.
