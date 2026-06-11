# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/signal.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/signal.h`
Purpose: Xtensa signal-number and sigaction UAPI. Key symbols: `_NSIG`, signal constants, `SA_RESTORER`, `sigset_t`, `struct sigaction`, `stack_t`. Integration role: core signal ABI for libc and kernel. Risks/study notes: fixed numbering/layout; `SIGRTMIN/MAX` and restorer support are arch-specific.
