# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_power7.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_power7.S`
Purpose: POWER7-specialized copy-to/from-user implementation with both non-VMX and VMX fast paths. Important pieces are exception-table error ladders, stream prefetch setup, aligned versus permuting VMX copy loops, and the fallback to `__copy_tofrom_user_base` on some faults. Integration depends on `stubs.S`, `ppc_asm.h`, and validation C code; study notes are that this file mixes kernel-like exception recovery with vector-state assumptions, making it the trickiest path in the suite.
