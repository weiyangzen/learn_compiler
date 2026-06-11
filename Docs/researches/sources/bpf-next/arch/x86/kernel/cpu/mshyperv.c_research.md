# Research: sources/bpf-next/arch/x86/kernel/cpu/mshyperv.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mshyperv.c`
Hyper-V platform-detection and x86 integration layer: CPUID/MSR discovery, nested/paravisor MSR routing, sysvec interrupt handlers, clocksource hooks, kexec/crash shutdown, AP bring-up hooks, and isolation-mode-specific behavior (SNP/TDX/VBS). Important symbols include `ms_hyperv`, `hv_nested`, `hv_get_msr()/hv_set_msr()`, the sysvec handlers, `ms_hyperv_init_platform()`, and the exported `hypervisor_x86` descriptor `x86_hyper_ms_hyperv`. It depends on extensive x86/platform infrastructure: APIC, NMI, clocksource, ACPI, paravisor helpers, Hyper-V headers, and confidential-computing feature plumbing. Risks are high because behavior pivots on many feature bits and environment modes; study the nested/paravisor MSR translation, interrupt-vector reservation, and isolation-specific overrides carefully.
