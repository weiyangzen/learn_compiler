# Research: sources/bpf-next/tools/testing/selftests/kvm/steal_time.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/steal_time.c`
- Purpose: multi-architecture paravirtual stolen-time test that validates guest-visible steal time against host-induced preemption.
- Key pieces: each architecture supplies its own guest ABI plumbing (`MSR_KVM_STEAL_TIME`, SMCCC PV-time, SBI STA shared memory, or LoongArch device attrs) through `is_steal_time_supported()`, `steal_time_init()`, `check_steal_time_uapi()`, and arch-specific `guest_code()`; common code creates `NR_VCPUS`, runs a busy host thread pinned to the same CPU, and compares measured stolen time to `run_delay`.
- Dependencies / risks / notes: strongly scheduler/timing dependent and intentionally pins everything to CPU0 to force contention; UAPI checks focus on alignment/reserved-bit validation before the functional loop; the integration role is to verify both the setup interface and the monotonic accounting path under real preemption.
