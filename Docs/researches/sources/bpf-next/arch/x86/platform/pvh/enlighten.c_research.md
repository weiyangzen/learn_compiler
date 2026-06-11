# Research: sources/bpf-next/arch/x86/platform/pvh/enlighten.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/pvh/enlighten.c`
Builds synthetic `boot_params` from Xen PVH `hvm_start_info`, including e820, cmdline, initrd, and ACPI RSDP propagation, while exposing `__weak` hooks for hypervisor-specific memory-map and Xen init logic. Dependencies are Xen headers, e820 layout, and boot protocol constants; integration is pre-`startup_{32,64}` bootparam construction. Study note: version-0 non-Xen PVH is explicitly unsupported and BUGs out.
