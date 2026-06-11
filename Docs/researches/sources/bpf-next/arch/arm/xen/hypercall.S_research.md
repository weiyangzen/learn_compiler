# Research: sources/bpf-next/arch/arm/xen/hypercall.S

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/xen/hypercall.S`
- Assembly wrappers for Xen ARM hypercalls using `hvc` with immediate `0xEA1`, matching Xen’s ARM calling convention where arg5 lives in `r4` and hypercall number in `r12`.
- Key exports are `HYPERVISOR_*` wrappers and `privcmd_call`. Integration is ABI-critical; study notes are the special userspace access enable/disable around `privcmd_call` and the manual stack shuffle for 5-argument calls.
