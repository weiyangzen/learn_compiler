# Research: sources/binutils-gdb/sim/testsuite/bfin/se_rts_rti.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_rts_rti.S`
Purpose: negative-hazard test for return instructions placed after interrupt/exception returns inside handlers. The setup primes `RETS=USER_CODE`, raises many events, and expects the handler `RTI`/`RTN`/`RTX` to win over trailing `RTS` instructions.

Important symbols/configuration: reset writes every EVT entry, sets `RETS` to `USER_CODE`, raises events 2 and 5 through 15, then enters `USER_CODE` via `RTI`. Each handler has the pattern `RTI/RTN/RTX; NOP; NOP; RTS;` and should return using the first return instruction, never falling through to `RTS`. `USER_CODE` executes `EXCPT 0x5` then passes.

Dependencies: standard operating harness and MMR symbols. The event storm before `USER_CODE` ensures all handler variants are exercised.

Integration role: sequencer correctness test for control-transfer termination: once a return-from-event instruction executes, later instructions in the handler bundle/path must not affect control flow. This is useful for simulator pipeline flush behavior.

Risks: success is purely “reached pass,” with no handler-specific counters. If some events were masked or never taken, the lack of direct assertions would hide that.

Study notes: the file is less about the explicit `EXCPT 0x5` in `USER_CODE` and more about the impossible-looking `RTI ... RTS` tail sequences in every handler.
