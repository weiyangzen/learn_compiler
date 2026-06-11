# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/kvm.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/kvm.h`
Purpose: large PowerPC KVM ABI header covering vCPU regs/sregs, guest debug, BookE MMU state, HTAB, MMUv3, XICS/XIVE device APIs, one-reg IDs, perf/PMU registers, TM state, and many PPC-specific ioctls/structures. Dependencies/integration: this is the primary user/kernel virtualization ABI for PPC guests and userspace VMMs; risk/study note: nearly every numeric constant here is externally consumed, and the feature/update-bit model in `kvm_sregs` is the main key to partial compatibility across CPU generations.
