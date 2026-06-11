# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_g2_overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_g2_overflow.s`
Huge TLS object overflow test for `movz x0, #:tprel_g2:i`. `ff` is enormous (`2^49` scale), forcing `i` beyond the top encodable TPREL slice range. Integration role is negative testing for the highest TPREL slice. Risk/study: `.zero` size is the whole test.
