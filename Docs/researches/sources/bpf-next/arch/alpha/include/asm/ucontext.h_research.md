# Research: sources/bpf-next/arch/alpha/include/asm/ucontext.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/ucontext.h`
Purpose: Alpha `ucontext` layout for signal frames. Key symbols: `struct ucontext` with `uc_osf_sigmask`, `sigcontext`, `sigset_t`. Depends on signal ABI types. Role: user-visible signal ABI structure. Risks/study: field ordering is ABI-sensitive, especially the legacy OSF mask placement.
