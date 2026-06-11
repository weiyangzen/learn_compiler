# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zknd-32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknd-32.s`
Purpose: positive RV32 crypto test for `Zknd` AES decryption word instructions. Symbols/config: `target`; uses `aes32dsi` and `aes32dsmi` with round-selector immediate `2`. Dependencies/integration: depends on crypto extension gating and immediate-field validation. Risks/study: minimal but enough to exercise mnemonic presence.
