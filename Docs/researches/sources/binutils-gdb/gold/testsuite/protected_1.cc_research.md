# Research: sources/binutils-gdb/gold/testsuite/protected_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/protected_1.cc`
Purpose: provider shared-library source for protected-symbol semantics. It defines protected `f1`, protected `extern "C" f2` via asm directive, and `get_f2_addr()` returning `f2`; integration is to test intra-DSO calls and address identity for protected exports. Risk/study: comment notes source-level visibility on `f2` is avoided to preserve GOT-based access.
