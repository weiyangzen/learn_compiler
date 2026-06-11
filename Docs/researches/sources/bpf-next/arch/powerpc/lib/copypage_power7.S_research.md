# Research: sources/bpf-next/arch/powerpc/lib/copypage_power7.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copypage_power7.S`
POWER7-specialized page copy using stream prefetch setup and, when `CONFIG_ALTIVEC` is enabled and `enter_vmx_ops()` succeeds, a VMX 128-byte loop. The fallback path is still highly unrolled scalar GPR code over 128-byte chunks. Integration is architecture- and page-size-specific; risks are VMX state transitions and the assumption of page alignment for the stream setup.
