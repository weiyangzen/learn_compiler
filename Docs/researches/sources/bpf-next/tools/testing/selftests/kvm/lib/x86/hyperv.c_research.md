# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/hyperv.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/hyperv.c`
- Purpose: x86 Hyper-V support helpers for fetching supported Hyper-V CPUID leaves, applying them to vCPUs, allocating guest Hyper-V assist pages, and enabling VP assist.
- Important symbols/config: `kvm_get_supported_hv_cpuid()`, `vcpu_set_hv_cpuid()`, `vcpu_get_supported_hv_cpuid()`, `kvm_hv_cpu_has()`, `vcpu_alloc_hyperv_test_pages()`, `enable_vp_assist()`.
- Dependencies/integration/risk/study notes: integrates with KVM Hyper-V capability ioctls and x86 VM helpers; merges generic supported CPUID with Hyper-V CPUID while intentionally dropping KVM’s own `0x400000xx` leaves. Risks are cached global CPUID state, no synchronization around one-time initialization, and implicit dependency on current_vp_assist global consumers elsewhere.
