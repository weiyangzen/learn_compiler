# Research: sources/binutils-gdb/sim/testsuite/bfin/se_misaligned_fetch.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_misaligned_fetch.S`
Purpose: exception test for instruction fetch from a misaligned address. It verifies that a misaligned indirect jump produces `EXCAUSE 0x2A` and that the exception handler can repair `RETX`.

Important symbols/configuration: `BEGIN` loads `P1=TARGET`, adds 1 to force odd alignment, and executes `JUMP (P1)`. `XHANDLE` saves state, extracts `EXCAUSE` from `SEQSTAT`, checks for `0x2A`, clears bit 0 of `P1`, writes the aligned address back to `RETX`, and sets `R5=-1` as the success flag. `END` asserts `CHECKREG(r5, 0xFFFFFFFF)` before `dbg_pass`.

Dependencies: uses `gen_int.inc` for interrupt-table setup, `selfcheck.inc` for assertions, and the explicit EVT constants in this file rather than `mmrs.inc`. It also depends on user/supervisor entry logic via `RTI`.

Integration role: targeted simulator correctness test for misaligned fetch exception generation and restart behavior. It exercises both fault classification and handler-based recovery.

Risks: if the simulator raises a different exception first, the handler takes the wrong path and the test may falsely pass via the comment-marked infinite-loop behavior. The test only covers an odd-address jump, not broader misaligned fetch sources.

Study notes: `BITCLR(r7, 0)` is the critical recovery step; it documents the expected architectural fixup for resuming after misaligned fetch.
