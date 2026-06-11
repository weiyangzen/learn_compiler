# Research: sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction1.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction1.S`
Purpose: exhaustive supervisor-mode test for many 16-bit undefined-instruction holes. It intentionally executes a long list of raw `.dw` encodings and counts how many raise undefined-instruction exceptions.

Important symbols/configuration: `BEGIN` pushes `RETI` for supervisor interrupt enable, then emits hundreds of `.dw` values representing illegal 16-bit opcodes. `XHANDLE` checks `EXCAUSE 0x21`, increments `R5`, advances `RETX` by 2 to skip the bad halfword, and returns via `RTX`. Final validation expects `R5 == 830`.

Dependencies: `gen_int.inc`, `mmrs.inc`, `selfcheck.inc`, and the full EVT bootstrap. Correct exception restart semantics are as important as correct opcode classification because the handler must step over every bad halfword.

Integration role: instruction-decoder coverage test for the simulator and possibly for binutils-generated binaries that embed raw opcode words. It gives broad evidence that reserved 16-bit holes trap as expected.

Risks: the file itself documents at least one hardware discrepancy (`0x27` comment), so exact counts may vary across implementations. The huge raw-opcode table is fragile: a bad restart address or word alignment bug can desynchronize the remainder of the test.

Study notes: this is a decoder sweep, not a semantic program; the important thing is the exception count and the handler’s `RETX += 2` discipline.
