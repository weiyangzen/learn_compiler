# Research: sources/bpf-next/include/xen/arm/hypercall.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/hypercall.h`
ARM Xen hypercall API surface: declarations for `privcmd_call` and typed `HYPERVISOR_*` wrappers, plus small inline helpers for `platform_op` versioning and suspend via `sched_op`. Dependencies are Xen public interface headers; integration is the architecture-specific syscall boundary, with risks concentrated in ABI exactness, pointer lifetimes, and mismatch between declared return types (`unsigned long` vs `int`) across operations.
