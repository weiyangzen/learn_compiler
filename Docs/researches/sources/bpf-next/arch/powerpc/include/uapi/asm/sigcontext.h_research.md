# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/sigcontext.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/sigcontext.h`
Purpose: defines PowerPC signal context layout, including PPC64 embedded GPR/FPR/VMX/VSX save areas and PPC32 pointer semantics. Dependencies/integration: tightly coupled to ptrace and ELF register-set definitions; risk/study note: the long PPC64 comment is the key guide to how VMX/VSX state is packed for signal delivery compatibility.
