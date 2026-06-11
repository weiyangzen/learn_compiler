# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx512vl.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-avx512vl.s`
Purpose: verifies AVX-512VL instructions are rejected when the feature is disabled. Important items: `.arch .noavx512vl` plus `vp2intersectd/q` on YMM/XMM. Integration role: feature-gating test rather than operand-form testing. Risks/study notes: tiny but important for `.arch` override behavior.
