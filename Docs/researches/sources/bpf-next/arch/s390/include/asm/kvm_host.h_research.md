# Research: sources/bpf-next/arch/s390/include/asm/kvm_host.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kvm_host.h`
Main s390 KVM host header: requests, vCPU/VM stats, program-interruption codes, guest interrupt priority ordering, local/float interrupt queues, debug state, crypto control blocks, GISA/GIB/GISA interrupt state, PV state, VM-wide architecture state, and numerous inline stubs/capability flags. Important symbols include `KVM_REQ_*`, `enum irq_types`, `struct kvm_vcpu_arch`, `struct kvm_arch`, `sie64a()`, GISC registration, async page-fault hooks, and zPCI KVM hook integration. This is the core integration surface between generic KVM, s390 SIE virtualization, MMU/gmap, crypto/AP, PV/UV, GISA interrupting, and zPCI passthrough; main study risks are concurrency around interrupt lists/locks, packed feature bitmaps, and hidden ABI coupling to the SIE block layout defined in `kvm_host_types.h`.
