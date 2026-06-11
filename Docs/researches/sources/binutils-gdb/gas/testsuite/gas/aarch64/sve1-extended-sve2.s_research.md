# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve1-extended-sve2.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve1-extended-sve2.s`
Negative AArch64 GAS test ensuring SVE2-only forms that reuse SVE mnemonics (`ext`, `ldnt1*`, `mla/mls/mul`, `splice`, `sqadd/sub`, `tbl`, `umulh`, `uqadd/sub`, etc.) are rejected when only `+sve` is enabled. It depends on the shared opcode parser used by `sve2.s`; the main risk is mnemonic alias leakage where feature gating is checked too late or on the wrong operand form.
