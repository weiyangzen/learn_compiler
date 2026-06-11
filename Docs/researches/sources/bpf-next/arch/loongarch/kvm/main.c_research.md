# Research: sources/bpf-next/arch/loongarch/kvm/main.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/main.c`
- Global LoongArch KVM initialization: guest CSR classification, per-CPU VMCS/context allocation, virtualization enable/disable, VPID management, and device registration.
- `gcsr_flag[]` distinguishes hardware-backed vs software-emulated guest CSRs; `kvm_init_gcsr_flag()` explicitly enumerates both sets, including optional message-interrupt CSRs.
- `kvm_check_vpid()` and `kvm_update_vpid()` manage per-CPU guest TLB tag reuse and trigger global TLB flush on wrap; they also clear guest `LLBCTL` state when mappings may have changed.
- `kvm_arch_enable_virtualization_cpu()` programs `GCFG/GSTAT/GINTC/GTLBC` root controls, enables TGID use, flushes guest TLBs, and invalidates cached `last_vcpu` across suspend/resume.
- Risks/study notes: initialization registers multiple device types in sequence and returns early on error without visible rollback for already-registered earlier device ops; CSR classification here directly controls behavior in exit emulation.
