# Research: sources/bpf-next/arch/x86/xen/enlighten_hvm.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/enlighten_hvm.c`
- Purpose: HVM/PVH guest initialization path and runtime hooks.
- Important symbols: `shared_info_pfn`, `xen_percpu_upcall`, `xen_hvm_init_shared_info()`, `reserve_shared_info()`, `init_hvm_pv_info()`, `sysvec_xen_hvm_callback`, CPU hotplug callbacks, `x86_hyper_xen_hvm`.
- Behavior: reserves and maps a shared-info page, identifies Xen version/domain mode via CPUID, sets up event-channel callback handling, installs Xen IRQ/time/MMU ops, prepares per-CPU upcall vectors/timers, and overrides shutdown/crash hooks for kexec/crash dump cases.
- Dependencies/integration: wired into the x86 hypervisor-detection framework as `x86_hyper_xen_hvm`; uses Xen HVM CPUID leaves, memory ops, ACPI CPU UID mapping, APIC/interrupt plumbing, and the common helpers from `enlighten.c`.
- Risks: `nopv` handling is nuanced and differs between regular HVM and PVH boot entries; stale `xen_vcpu` pointers after remapping shared_info must be reset; CPU bringup depends on vector callback and pvclock feature combinations.
- Study notes: `xen_hvm_guest_late_init()` contains the PVH-specific late adjustments even on the HVM path, making it important when tracing mixed HVM/PVH behavior.
