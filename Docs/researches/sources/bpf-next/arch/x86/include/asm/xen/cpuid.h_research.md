# Research: sources/bpf-next/arch/x86/include/asm/xen/cpuid.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/cpuid.h`
Purpose: defines Xen CPUID leaf layout and feature bits used to detect Xen and query paravirtual/HVM capabilities. Important symbols: `XEN_CPUID_FIRST_LEAF`, signature constants, `XEN_CPUID_TSC_*`, `XEN_HVM_CPUID_*`, `XEN_CPUID_MACHINE_ADDRESS_WIDTH_MASK`. Dependencies/integration: paired with CPUID probing in Xen guest code and KVM/Xen emulation paths that must honor the documented leaf/subleaf contract. Risks/study notes: values are part of the guest/hypervisor ABI; mis-decoding feature bits changes timer, MSI destination ID, or event-channel behavior.
