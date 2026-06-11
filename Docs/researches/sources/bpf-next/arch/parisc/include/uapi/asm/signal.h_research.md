# Research: sources/bpf-next/arch/parisc/include/uapi/asm/signal.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/signal.h`
Purpose: PA-RISC signal-number and signal-frame UAPI.

Important symbols/configuration:
- Defines signal numbers 1..31, real-time range, `SA_*` flags, alt-stack sizes.
- Declares `sigset_t`, `old_sigset_t`, and `stack_t`.

Dependencies/integration:
- Used by signal syscalls, libc, and signal-frame code.

Risks/study notes:
- Signal numbers and `sigset_t` width are user ABI.
- `SIGSYS` and `SIGUNUSED` alias 31.
