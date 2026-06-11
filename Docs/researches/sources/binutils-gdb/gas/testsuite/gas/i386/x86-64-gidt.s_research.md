# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gidt.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-gidt.s`
Purpose: verify descriptor-table load/store mnemonics in 64-bit mode.

Important symbols/configuration: `.text`, label `foo`; tests `sidt`, `lidt`, `sgdt`, `lgdt` and their `q` suffixed aliases, all on `(%rax)`, followed by `.p2align 4,0`.

Dependencies: depends on GAS recognizing both unsuffixed and explicit `q` forms for the same address size.

Integration role: small regression fixture for privileged descriptor-table instruction spellings.

Risks: only one addressing mode is exercised, and no Intel-syntax mirror is present. The actual distinction between suffixed and unsuffixed spellings is not documented in-file.

Study notes: the value here is mnemonic normalization, not operand complexity.
