# Research: sources/bpf-next/arch/arm64/kernel/machine_kexec.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/machine_kexec.c`
Purpose: arm64 runtime kexec/kdump execution path, relocation-page-table setup, crashkernel preservation, and hibernation crash-memory interaction. Important symbols are `machine_kexec_prepare()`, `machine_kexec_post_load()`, `machine_kexec()`, `machine_crash_shutdown()`, and crash/hibernate helpers like `crash_prepare_suspend()`, `crash_is_nosave()`. Dependencies include CPU stop/offline guarantees, transitional page-table builders, EL2 vector copy support, cache maintenance, and the relocation stub copied into control pages. Integration role: it is the architecture handoff from current kernel to next kernel or purgatory. Risks are stale CPUs, in-place vs relocated image divergence, EL2 vector state under nVHE, and preserving crashkernel memory correctly across hibernation. Study notes: `IND_DONE` is the important branch between direct/in-place execution and relocation path.
