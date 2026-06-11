# Research: sources/bpf-next/arch/x86/include/asm/pvclock-abi.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/pvclock-abi.h`
- Hypervisor/guest ABI header for paravirtual clock structures `pvclock_vcpu_time_info` and `pvclock_wall_clock`, plus flag bits like `PVCLOCK_TSC_STABLE_BIT`.
- Explicitly ABI-frozen for Xen/KVM; all structs are packed and size-sensitive. Primary risk is any layout change breaking guest/hypervisor compatibility; study the versioning protocol comments because readers must do stable double-reads.
