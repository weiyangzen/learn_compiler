# Research: sources/bpf-next/arch/x86/include/asm/vmxfeatures.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vmxfeatures.h`
Purpose: enumerates VMX capability bits as indices in a normalized software bitmap. Important symbols: `NVMXINTS` and `VMX_FEATURE_*` constants for pin-based controls, EPT/VPID/APIC/VMFUNC features, primary/secondary/tertiary execution controls. Dependencies/integration: paired with `VMCS_CONTROL_BIT()` in `vmx.h` and with CPU capability reporting logic; comments indicate which names surface in `/proc/cpuinfo`. Risk/study note: these are not raw hardware bit positions in the control MSRs; they are organized software indices, so consumers must convert them appropriately.
