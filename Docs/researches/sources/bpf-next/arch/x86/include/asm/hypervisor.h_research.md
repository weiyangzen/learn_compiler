# Research: sources/bpf-next/arch/x86/include/asm/hypervisor.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hypervisor.h`
Defines x86 hypervisor type enum and, when guest support is enabled, the `hypervisor_x86` descriptor used for detection and init/runtime callbacks. It coordinates KVM/VMware/Xen/Hyper-V/Jailhouse/ACRN/bhyve platform setup; study the config split because the non-guest build collapses behavior to “native only”.
