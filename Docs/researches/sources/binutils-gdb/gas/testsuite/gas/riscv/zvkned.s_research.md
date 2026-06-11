# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zvkned.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkned.s`
Purpose: positive vector AES-specific coverage for `Zvkned`. Symbols/config: includes `.vv` and `.vs` round ops, key schedule immediates, and `vaesz`. Dependencies/integration: tests both vector-vector and vector-scalar AES encodings plus immediate constraints. Risks/study: broad family sampler; immediate values `2` and `14` likely chosen as valid boundaries.
