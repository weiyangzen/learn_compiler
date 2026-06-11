# Research: sources/bpf-next/arch/x86/virt/hw.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/hw.c`
Purpose: common x86 host-virtualization enable/disable framework used by KVM for VMX or SVM, including emergency shutdown on reboot/crash. Important symbols: `struct x86_virt_ops`, `virt_ops`, `virt_rebooting`, per-CPU `virtualization_nr_users`, emergency callback registration, VMX/SVM init/enable/disable paths, `x86_virt_get_ref()`, `x86_virt_put_ref()`, `x86_virt_emergency_disable_virtualization_cpu()`, `x86_virt_init()`. Dependencies: CR4/VMX MSRs, EFER/SVM, Intel PT handling, per-CPU VMCS allocation, RCU callback for KVM. Integration role: reference-counted hardware virtualization ownership layer under KVM. Risks/study notes: emergency disable paths are NMI/reboot sensitive; VMX/SVM mutual exclusivity is assumed; per-CPU state plus preemption guards enforce CPU-local enable symmetry.
