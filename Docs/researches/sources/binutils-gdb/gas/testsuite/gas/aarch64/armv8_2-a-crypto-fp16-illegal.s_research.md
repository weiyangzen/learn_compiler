# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-crypto-fp16-illegal.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-crypto-fp16-illegal.s`
Negative test for Armv8.2 crypto/fp16 instruction parsing: it feeds wrong register classes, wrong vector arrangements, and out-of-range immediates to SHA-512 and bitmanip instructions like `sha512h`, `sha512su1`, `eor3`, `rax1`, and `xar`. Its role is operand-validator coverage, and the study note is that many failures are intentionally type-shape rather than feature-gating failures.
