# Research: sources/bpf-next/tools/testing/selftests/kvm/system_counter_offset_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/system_counter_offset_test.c`
- Purpose: x86-only test for userspace adjustment of the guest-visible system counter through `KVM_VCPU_TSC_OFFSET`.
- Key pieces: `test_cases[]` covers zero and +/-180-second offsets; `setup_system_counter()` writes the vCPU device attr; the guest reads `rdtsc()`, and the host brackets each `KVM_RUN` with `host_read_guest_system_counter()` to assert the guest value fell within the expected interval.
- Dependencies / risks / notes: depends on `KVM_VCPU_TSC_CTRL/KVM_VCPU_TSC_OFFSET` device attrs and is unimplemented for other architectures; correctness is range-based because the counter is sampled concurrently on host and guest; it is effectively a UAPI visibility test for per-vCPU TSC offsetting.
