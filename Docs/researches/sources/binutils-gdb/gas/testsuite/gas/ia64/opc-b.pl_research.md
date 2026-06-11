# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-b.pl

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-b.pl`
Purpose: Perl generator for branch-opcode coverage, building every combination of branch hints/qualifiers for IP-relative, indirect, and `brp*` forms, plus final control-flow ops like `cover`, `rfi`, `bsw.*`, `epc`. Important symbols/config: qualifier arrays (`@ph`, `@bwh`, `@dh`, `@iprel`, `@indir`), and rule tables `%noqual`/`%slottwo` that encode which branch families may not be predicated or must occupy slot 2. Integration role: source-of-truth for `opc-b.s`; it captures assembler-encoding policy in data rather than hand-written listings. Risks/study notes: correctness hinges on those qualifier tables; if ISA rules change, generated coverage can silently omit or overgenerate cases.
