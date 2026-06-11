# Research: sources/bpf-next/arch/x86/xen/Kconfig

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/Kconfig`
- Purpose: Kconfig surface for x86 Xen guest support, splitting PV, PVHVM, PVH, Dom0, debugfs, and safety toggles.
- Important symbols/configuration: root `CONFIG_XEN`; mode flags `XEN_PV`, `XEN_PVHVM`, `XEN_PVH`, `XEN_DOM0`; support knobs `XEN_DEBUG_FS`, `XEN_PV_MSR_SAFE`, and `XEN_512GB`.
- Dependencies: ties Xen support to paravirt, APIC/TSC/ACPI/PCI combinations, and selects supporting subsystems like `PARAVIRT_CLOCK`, `HIBERNATE_CALLBACKS`, `SWIOTLB_XEN`, `PVH`, and `X86_X2APIC`.
- Integration role: these flags drive which objects are built in `arch/x86/xen/Makefile` and gate a large amount of runtime mode-specific code.
- Risks: configuration combinations materially change boot paths and feature exposure; `XEN_PV_MSR_SAFE` defaults toward fault-safe MSR access, trading some performance for robustness.
- Study notes: `XEN_PV` is x86_64-only here, while `XEN_PVHVM` is a def_bool helper and `XEN_PVHVM_GUEST` is the visible option.
