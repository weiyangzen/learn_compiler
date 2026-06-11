# Research: sources/bpf-next/arch/mips/include/uapi/asm/signal.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/signal.h`
- Purpose: defines MIPS user-visible signal numbers, signal sets, `sigaction`, and alternate signal stack ABI.
- Important symbols: `_NSIG`, `sigset_t`, full signal numbering table, `SA_*` flags, `SIGRTMIN/MAX`, `MINSIGSTKSZ`, `SIGSTKSZ`, `stack_t`.
- Dependencies/integration: pulls in `linux/types.h` and `asm-generic/signal-defs.h`; used by libc/syscall ABI, signal frame setup, and assembly offset generation elsewhere.
- Risks/study notes: comments note removed `SA_RESTORER` functionality but preserved bit reservation; signal numbering and structure layout are strict ABI.
