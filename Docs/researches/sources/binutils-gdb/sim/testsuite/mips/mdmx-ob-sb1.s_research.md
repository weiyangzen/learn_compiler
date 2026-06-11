# Research: sources/binutils-gdb/sim/testsuite/mips/mdmx-ob-sb1.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/mdmx-ob-sb1.s`
- Purpose: SB-1-specific MDMX `.ob` regression, mostly for `pavg`, `pabsdiff`, and accumulator variant `pabsdiffc`.
- Important symbols/configuration: uses helpers from `utils-mdmx.inc` like `ld_ob`, `ck_ob`, `ld_acc_ob`, `ck_acc_ob`; explicitly sets CP0 `Status.SBX`.
- Dependencies/integration: depends on MIPS harness plus unseen MDMX utility include. Combines SIMD vector and accumulator behavior with SB-1 extension enablement.
- Risks: exact packed-byte expectations are hard-coded; any endian/packing discrepancy will cascade. Coverage is narrower than the generic `mdmx-ob.s`.
- Study notes: good focused reference for SB-1-only opcode subset layered over MDMX machinery.
