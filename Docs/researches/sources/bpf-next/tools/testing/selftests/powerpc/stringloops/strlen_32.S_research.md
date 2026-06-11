# Research: sources/bpf-next/tools/testing/selftests/powerpc/stringloops/strlen_32.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/stringloops/strlen_32.S`
Purpose: optimized 32-bit `strlen` using word-at-a-time zero-byte detection. Important symbols: magic constants `0x01010101`/`0x80808080`, aligned and misaligned entry paths, and use of `cntlzw` to locate the zero byte. Integration role: assembly code-under-test when 32-bit build is enabled. Risks/study notes: comments explain the bit-hack well; the misaligned prologue intentionally masks bytes before the true string start to avoid false zero detection.
