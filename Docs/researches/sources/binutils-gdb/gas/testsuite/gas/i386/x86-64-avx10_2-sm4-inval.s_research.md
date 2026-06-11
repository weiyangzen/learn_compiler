# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-sm4-inval.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx10_2-sm4-inval.s`
- Purpose: negative SM4 test with `.arch .noavx10.2`, assembling `vsm4key4`/`vsm4rnds4` in ZMM/YMM/XMM forms that should fail.
- Dependencies/integration: validates that SM4 availability is tied to AVX10.2 feature gating; study note is that it complements the positive SM4 files whose enablement is otherwise implicit.
