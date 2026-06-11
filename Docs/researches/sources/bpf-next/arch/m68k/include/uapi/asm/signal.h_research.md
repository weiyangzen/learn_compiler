# Research: sources/bpf-next/arch/m68k/include/uapi/asm/signal.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/uapi/asm/signal.h`
Purpose: userspace signal numbers, `sigaction`, and altstack ABI. Key symbols: `SIG*`, `SIGRTMIN/MAX`, `struct sigaction`, `stack_t`. Integration/risk/study: libc-facing header; note non-kernel `NSIG`/`sigset_t` compatibility block.
