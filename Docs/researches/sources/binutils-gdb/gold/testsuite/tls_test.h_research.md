# Research: sources/binutils-gdb/gold/testsuite/tls_test.h

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/tls_test.h`
- Purpose: declarations for TLS test functions and cross-file TLS variables.
- Symbols/config: prototypes for `t1..t_last`, address-taking helpers, `extern "C"` hooks `t11/t11_last`, extern TLS vars `o1/o2/o3`. Integration: shared API across test files and main harness. Risk/study: mixes C and C++ linkage intentionally.
