# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_clock_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_clock_test.c`
Tests `KVM_SET_CLOCK`/`KVM_GET_CLOCK` adjustment from userspace against guest `pvclock` reads. `test_cases[]` vary base KVM clock and realtime offset; host programs clock data before each guest sync, brackets execution with `KVM_GET_CLOCK`, and `handle_sync()` verifies the guest-observed pvclock cycle value falls within the start/end host range and has expected flags (`KVM_CLOCK_REALTIME | KVM_CLOCK_HOST_TSC`). Depends on pvclock MSRs and TSC-based system clocksource. Risk is low but timing-based; correctness is framed as range inclusion instead of exact equality.
