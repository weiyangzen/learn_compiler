# Research: sources/bpf-next/arch/arm64/tools/syscall_64.tbl

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/tools/syscall_64.tbl`
- Purpose: declarative syscall number table for arm64/native and shared “new-arch” numbering, including 32-bit/64-bit/time32 variants.
- Key symbols/config: multiplexed ABI tags like `common`, `32`, `64`, `time32`, `stat64`, `rlimit`.
- Dependencies/integration: feeds generated syscall dispatch headers/tables.
- Risks: duplicate-number multi-ABI rows require generator correctness; comments mark reserved gaps that must stay stable.
- Study notes: this file captures policy too: new architectures share this numbering model rather than older per-arch layouts.
