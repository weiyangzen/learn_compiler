# Research: sources/bpf-next/arch/alpha/include/uapi/asm/errno.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/errno.h`
Purpose: Alpha-specific errno number assignments. Key symbols: redefined `EAGAIN`, `EDEADLK`, many socket/stream/filesystem errors. Role: user ABI contract; values differ from some generic expectations. Risks/study: code assuming generic errno numbering would be wrong on Alpha.
