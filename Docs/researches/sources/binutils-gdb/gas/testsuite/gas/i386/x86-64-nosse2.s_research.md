# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-nosse2.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-nosse2.s`
Purpose: verifies `.arch .nosse2` blocks SSE2-family instructions. Important items: `.arch generic64`, `.arch .nosse2`, then `addps`, `paddb`, and `movq` XMM/GPR transfers. Integration role: architecture feature gating. Risks/study notes: mixes SSE1 and SSE2-adjacent forms, so failures likely encode the feature boundary.
