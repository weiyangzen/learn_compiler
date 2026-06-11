# Research: sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction2.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_undefinedinstruction2.S`
Purpose: second undefined-instruction sweep covering 16-bit special cases and some combinations that may raise either `EXCAUSE 0x21` or `0x22`. It also verifies precise progression through the raw opcode stream by tracking the expected next address in `R4`.

Important symbols/configuration: `STARTSUP` seeds `R4 = BEGIN`, and the exception handler increments `R4` by 2 on each trap, then compares it to `RETX`; mismatch triggers `dbg_fail`. `XHANDLE` accepts both undefined-instruction (`0x21`) and illegal-instruction-combination (`0x22`) causes, advances `RETX` by 2, and increments `R5`. The huge `.dw` table is heavily annotated with `#if 0` and `.ifndef BFIN_HW` blocks documenting encodings hardware accepts even if documentation suggests otherwise; expected counts differ between simulator and hardware (`2651 - 507` vs `2651 - 524`).

Dependencies: same bootstrap as `se_undefinedinstruction1.S`, plus conditional assembly on `BFIN_HW`. The lean handler is intentionally destructive to make this large sweep run faster.

Integration role: deeper decoder conformance matrix for edge-case special encodings, with explicit accommodation for hardware/simulator divergence. It is especially relevant for binary-tooling research because the raw table encodes many reserved-but-near-valid forms.

Risks: the file deliberately bakes in hardware quirks and conditional expectations, so portability across Blackfin variants is limited. Because the handler is optimized and skips state saves, any unexpected nested event or side effect will corrupt the test quickly.

Study notes: `R4` as a shadow PC is the best detail here; unlike the first undefined-instruction test, this one also asserts the handler is stepping through the table at exactly the right halfword cadence.
