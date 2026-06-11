# Research: sources/bpf-next/arch/x86/include/uapi/asm/debugreg.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/debugreg.h`
Purpose: UAPI constants for x86 debug registers DR0-DR7 and their bitfields. Important symbols: `DR_STATUS`, `DR_CONTROL`, trap bits, `DR6_RESERVED`, `DR_RW_*`, `DR_LEN_*`, `DR_CONTROL_RESERVED`. Dependencies/integration: used by ptrace/debuggers/perf-like tooling and kernel-user interfaces around hardware breakpoints. Risks/study notes: comments note architectural evolution of DR6 bits; legacy macro names persist despite changed semantics.
