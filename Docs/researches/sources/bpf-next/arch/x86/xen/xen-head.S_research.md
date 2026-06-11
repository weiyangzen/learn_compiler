# Research: sources/bpf-next/arch/x86/xen/xen-head.S

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/xen-head.S`
Purpose: early Xen x86 entry and HVM hypercall dispatch assembly, plus Xen ELF notes advertising guest capabilities.
Key pieces: PV startup `startup_xen`; SMP bringup symbols `asm_cpu_bringup_and_idle`/`xen_cpu_bringup_again`; HVM hypercall selector `xen_hypercall_hvm` choosing `vmmcall` vs `vmcall`; extensive `ELFNOTE()` metadata for PV/PVH/Dom0 features.
Integration/risk/study: bootloader/hypervisor-facing ABI file; ELF notes control how Xen loads the kernel, so feature-bit and entry-note changes are compatibility-sensitive.
