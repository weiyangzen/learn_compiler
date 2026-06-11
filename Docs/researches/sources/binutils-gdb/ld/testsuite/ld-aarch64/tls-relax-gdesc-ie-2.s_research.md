# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie-2.s`
Non-consecutive TLSDESC-to-IE relaxation test. `adrp`, `ldr`, `add`, and `.tlsdesccall` are separated by `nop`s to ensure the optimizer can still recognize the pattern. Integration role is robustness of pattern matching. Risk/study: spacing is intentional.
