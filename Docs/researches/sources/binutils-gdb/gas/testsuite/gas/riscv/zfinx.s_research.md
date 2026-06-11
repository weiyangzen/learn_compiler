# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zfinx.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zfinx.s`
Purpose: broad positive coverage for `Zfinx` single-precision integer-register FP syntax. Symbols/config: `target`; arithmetic, fused ops, conversions, sign ops, compares, aliases, and classification. Dependencies/integration: same parser behavior as classic FP ops, but with integer regs instead of FPRs. Risks/study: key file for ensuring the assembler’s operand class switches correctly under `Zfinx`.
