# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_cpuid.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_cpuid.c`
Tests `KVM_GET_SUPPORTED_HV_CPUID` both per-vCPU and system-wide, with and without in-kernel APIC and with optional eVMCS exposure. `test_hv_cpuid()` validates leaf count, leaf range, zeroed metadata fields, specific feature bits (`Direct Synthetic Timers`, `Cluster IPI`, `Enlightened MSR-Bitmap`, eVMCS version encoding), and `test_hv_cpuid_e2big()` checks error handling. Depends on Hyper-V capability ioctls and VMX/eVMCS availability. Study note: the file is mostly about enumerated ABI shape, not execution.
