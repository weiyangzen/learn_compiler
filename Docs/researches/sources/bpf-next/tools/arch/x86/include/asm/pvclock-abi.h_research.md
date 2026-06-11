# Research: sources/bpf-next/tools/arch/x86/include/asm/pvclock-abi.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/pvclock-abi.h`
- Hypervisor/guest ABI definitions for paravirtual time: `struct pvclock_vcpu_time_info`, `struct pvclock_wall_clock`, and flag bits like `PVCLOCK_TSC_STABLE_BIT`.
- The file is explicit that these structs must not change; both Xen and KVM use them. Main study note is the versioning protocol: writers toggle odd/even version values around updates so readers can validate a consistent snapshot.
