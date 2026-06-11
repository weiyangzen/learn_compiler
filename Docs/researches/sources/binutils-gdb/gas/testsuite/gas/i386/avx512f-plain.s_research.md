# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-plain.s

Source group: `group-000234-5614dc4f73e0`
Grouped report: `Docs/researches/groups/group-000234-5614dc4f73e0_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-plain.s`
Purpose: verify that enabling `.arch .avx512f` also permits related instructions from VAES, GFNI, and VPCLMULQDQ, then compare with explicit per-feature enables.

Important symbols/configuration: `.arch generic32`, `.arch .avx512f`, later `.arch .vaes`, `.arch .gfni`, `.arch .vpclmulqdq`, and `_start`. The tested instructions are `vaesenc`, `vgf2p8mulb`, and `vpclmulqdq`, followed by `.p2align 4,0`.

Dependencies: depends on GAS architecture-feature gating and feature implication logic, not on complex EVEX operand parsing.

Integration role: feature-flag coverage. It checks whether instruction availability tracks architectural enablement as expected.

Risks: very small corpus. It proves a few representative instructions only, so broader feature-implication behavior is outside the visible scope.

Study notes: this file is about `.arch` state transitions, not instruction encoding variety. The repeated instructions under narrower feature flags help isolate which feature bit authorizes each mnemonic.
