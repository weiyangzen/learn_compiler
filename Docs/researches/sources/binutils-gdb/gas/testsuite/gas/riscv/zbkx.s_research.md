# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zbkx.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkx.s`
Purpose: minimal positive GAS testcase for RISC-V `Zbkx` crossbar permute mnemonics. Symbols/config: only `target`; exercises `xperm4` and `xperm8` on integer regs. Dependencies/integration: depends on the RISC-V opcode table and extension gating for `Zbkx`; likely paired with expected disassembly/encoding checks elsewhere. Risks/study: tiny surface area, so it proves mnemonic acceptance but not operand errors or aliasing behavior.
