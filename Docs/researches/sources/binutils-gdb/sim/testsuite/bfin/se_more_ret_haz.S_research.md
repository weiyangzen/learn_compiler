# Research: sources/binutils-gdb/sim/testsuite/bfin/se_more_ret_haz.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_more_ret_haz.S`
Purpose: hazard test for return instructions following explicit moves/pops into return-address system registers. It checks `RTN`, `RTX`, and `RTI` redirection behavior through event handlers.

Important symbols/configuration: main code raises NMI (`RAISE 2`), then `EXCPT 5`, then hardware error (`RAISE 5`), and after each expects the instruction immediately after the event not to execute (`CHECKREG(r2, 0)`). The handlers write target labels into `RETN`, `RETX`, and `RETI` by pushing `R1` to the stack and popping into the return register just before the return instruction. `HWHANDLE` routes directly to `END`.

Dependencies: depends on `gen_int.inc`/EVT bootstrap, `CHECKREG`, and supervisor-mode startup (`JUMP STARTSUP`). The explicit `[--SP]=RETI` in `BEGIN` enables interrupt nesting in supervisor mode.

Integration role: validates precise timing of return-address register updates when the return instruction follows a move/pop sequence closely. This is a classic simulator hazard case because the write and control transfer are adjacent.

Risks: the file only checks that the post-event “BAD” write to `R2.L` is skipped; it does not validate every handler side effect. The test assumes event delivery order and write visibility exactly match hardware.

Study notes: the stack-pop form (`RETN = [SP++]`, etc.) is the key hazard stimulus; that is what distinguishes this from simpler return-redirection tests.
