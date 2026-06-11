# Research: sources/bpf-next/arch/x86/include/asm/sigcontext.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sigcontext.h`
- Legacy wrapper that just includes `uapi/asm/sigcontext.h`.
- Integration role is compatibility for in-kernel includes. Study note: the real definitions live in UAPI, not here.
