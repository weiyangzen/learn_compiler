# Research: sources/bpf-next/arch/x86/kernel/cpu/vmware.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/vmware.c`
Provides VMware hypervisor detection, hypercall transport, paravirt clock/steal-time setup, and hypervisor registration. Major symbols include `vmware_hypercall_slow()`, `vmware_platform()`, `vmware_platform_setup()`, steal-time helpers around `vmw_steal_time`, TDX and SEV-ES hypercall shims, and exported `x86_hyper_vmware`. Dependencies are broad: CPUID VMware leaves, DMI fallback, paravirt/static-call infrastructure, clocksource math, CPU hotplug, reboot notifier, APIC/MP parsing hooks, and confidential-computing hooks. Integration role is the x86 VMware platform backend; risks are many architecture-specific branches (`CONFIG_PARAVIRT`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_AMD_MEM_ENCRYPT`), hypercall-mode selection differences (`inl`, `vmcall`, `vmmcall`), and reliance on hypervisor-reported TSC frequency and stealclock semantics. Study note: detection and platform setup are separate; the former establishes hypervisor identity, the latter mutates global x86/paravirt ops.
