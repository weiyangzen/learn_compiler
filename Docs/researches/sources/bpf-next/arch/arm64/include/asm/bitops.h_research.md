# Research: sources/bpf-next/arch/arm64/include/asm/bitops.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/bitops.h`
Purpose: arm64 bitops wrapper that mostly delegates to asm-generic implementations. Key symbols: include gate `_LINUX_BITOPS_H`, imported builtin `ffs/fls/hweight`, atomic/lock/non-atomic/le helpers. Depends almost entirely on generic bitops headers; integration role is to select the arm64 bitops surface without custom logic. Risks/study: little arm64-specific behavior here, so relevant study is in the generic headers it pulls in.
