# Research: sources/bpf-next/tools/testing/selftests/powerpc/stringloops/memcmp_32.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/stringloops/memcmp_32.S`
Purpose: 32-bit PowerPC `memcmp` implementation under test. It compares words, then halfwords, then bytes, returning 1/-1/0 according to lexicographic order. Dependencies: `linux/export.h` and `asm/ppc_asm.h`. Integration role: code-under-test for `memcmp.c` when 32-bit build is enabled. Risks/study notes: this returns normalized signs, not raw byte differences, which is fine because the harness checks sign only.
