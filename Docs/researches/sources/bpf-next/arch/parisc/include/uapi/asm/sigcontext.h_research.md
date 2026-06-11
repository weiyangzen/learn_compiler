# Research: sources/bpf-next/arch/parisc/include/uapi/asm/sigcontext.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/sigcontext.h`
Purpose: PA-RISC signal-context ABI.

Important symbols/configuration:
- Flags `PARISC_SC_FLAG_ONSTACK`, `PARISC_SC_FLAG_IN_SYSCALL`.
- `struct sigcontext` stores flags, GPRs, FPRs, IASQ/IAOQ, SAR.

Dependencies/integration:
- Embedded in `ucontext` and signal frames.

Risks/study notes:
- User ABI for signal delivery/return; layout stability is critical.
