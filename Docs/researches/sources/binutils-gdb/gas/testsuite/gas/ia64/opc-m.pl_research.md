# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-m.pl

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-m.pl`
Purpose: generator for IA-64 memory/M-unit opcode coverage: integer and FP loads/stores, pair loads, prefetch, atomics, speculation checks, system ops, probes, and TLB/cache instructions. Important symbols/config: `@ldhint`, `@ldspec`, `@sthint`, `@lfhint`, and rotating `$i` create many displacement/hint combinations; `@inc3` constrains legal `fetchadd` increments. Integration role: emits `opc-m.s`. Risks/study notes: the displacement stream is synthetic and may hide accidental duplicates, but it usefully hits signed offset boundaries and postfix addressing forms.
