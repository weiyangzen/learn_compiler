# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-emac.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-emac.s`
- Purpose: exhaustive ColdFire EMAC assembler testcase covering accumulator moves and a very large generated matrix of `mac.w` and `mac.l` operand combinations.
- Important symbols/configuration: no function labels; special EMAC registers include `%acc0`-`%acc3` and `%accext01`/`%accext23`; a comment marks the bulk section as “Automated mac insns for testing”.
- Key instructions/configuration: initial hand-written cases cover `mac.w`, `mac.l`, `movclr.l`, and `move.l` transfers between accumulators and general registers/address registers; the generated matrix spans signed-half operands like `%d1l`, `%a1u`, scale/round modifiers `<<`, `>>`, `#1`, `#-1`, and memory/update forms such as `(%a3)`, `(%a3)&`, `(%a2)+`, `(%a2)+&`, `10(%a6)`, `10(%a6)&`, `-(%a1)`, `-(%a1)&`.
- Dependencies: depends on ColdFire EMAC-specific register classes, operand suffixes (`l`/`u` halves), and the special postmodifier `&` syntax being recognized by GAS.
- Integration role: this is effectively a parser/encoder stress test for EMAC addressing, accumulator selection, and operand-order legality, with especially heavy focus on `%acc1`/`%acc2` forms in the generated matrix.
- Risks/study notes: the file is huge but almost entirely positive coverage, so it is strong for combinatorial acceptance and weaker for illegal-form diagnostics; the `&` suffixed memory forms and accumulator move variants are the most ABI/tooling-relevant areas to study.
