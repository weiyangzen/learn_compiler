# Research: sources/bpf-next/arch/nios2/include/uapi/asm/sigcontext.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/uapi/asm/sigcontext.h`
Purpose: signal-context userspace ABI. Defines `MCONTEXT_VERSION` and `struct sigcontext` with `gregs[32]`; it is consumed by signal frame setup/restore. Risk/study note: versioning is explicitly checked during `rt_sigreturn`.
