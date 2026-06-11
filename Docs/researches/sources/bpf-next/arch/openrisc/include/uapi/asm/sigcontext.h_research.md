# Research: sources/bpf-next/arch/openrisc/include/uapi/asm/sigcontext.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/uapi/asm/sigcontext.h`
- Purpose: user-visible signal frame machine context.
- Important symbols: `struct sigcontext { struct user_regs_struct regs; union { fpcsr; oldmask; }; }`.
- Dependencies/integration: consumed by `kernel/signal.c`.
- Risks/study notes: `regs` must remain first; union keeps historical `oldmask` slot even though marked unused.
