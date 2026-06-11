# Research: sources/bpf-next/tools/testing/selftests/kvm/include/timer_test.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/timer_test.h`
- Purpose: shared config/state header for timer tests, defining default iteration/vCPU/timing parameters, `struct test_args`, per-vCPU shared data, and VM lifecycle hooks.
- Dependencies/integration: sits atop `kvm_util.h`; host and guest communicate through `test_args`, `vcpus[]`, and `vcpu_shared_data[]`. Risk/study: `counter_offset` is explicitly documented as mirroring `struct kvm_arm_counter_offset`, so ABI matching matters.
