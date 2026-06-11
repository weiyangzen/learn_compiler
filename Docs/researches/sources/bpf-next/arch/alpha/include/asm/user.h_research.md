# Research: sources/bpf-next/arch/alpha/include/asm/user.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/user.h`
Purpose: Alpha core-dump `struct user` definition. Key symbols: `struct user`, register array sizing via `EF_SIZE/8+32`, text/data/stack size/address fields. Depends on ptrace/reg/page headers. Role: user-space debugger/core-file ABI. Risks/study: layout is debugger-facing and should be treated as stable ABI.
