# Research: sources/binutils-gdb/gdb/nat/ppc-linux.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/ppc-linux.h`
Purpose: PowerPC Linux native constants and compatibility fallbacks. Important content: fallback `PT_*`, `PPC_FEATURE_*`, `PTRACE_*REGS`, and `NT_PPC_*` definitions preserve buildability against older libc/kernel headers; declares `ppc_linux_target_wordsize`. Integration: central ABI header for PPC nat code and regset handling. Risk/study note: many values are kernel ABI constants hard-coded for compatibility, so correctness depends on matching Linux ABI, not local headers.
