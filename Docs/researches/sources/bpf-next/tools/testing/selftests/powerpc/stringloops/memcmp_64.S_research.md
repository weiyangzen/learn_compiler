# Research: sources/bpf-next/tools/testing/selftests/powerpc/stringloops/memcmp_64.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/stringloops/memcmp_64.S`
Purpose: optimized 64-bit `memcmp` implementation with short-byte loop, aligned doubleword loop, and optional VMX fast paths for large buffers. Important symbols/configuration: endian-dependent load/permutation macros, `VMX_THRESH`, `ENTER_VMX_OPS`/`EXIT_VMX_OPS`, and multiple paths for same-offset versus different-offset buffers. Dependencies: local opcode/asm shims and Altivec support. Integration role: main performance-oriented code-under-test for 64-bit stringloops. Risks/study notes: this file is the densest artifact in the subset; study same-offset/different-offset dispatch first, then page-boundary safety in `.Lcmp_rest_lt8bytes`, then VMX paths. The manual save/restore and CR-branch choreography are easy bug sources.
