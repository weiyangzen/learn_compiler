# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_clock.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_clock.c`
Validates Hyper-V clocksource support in both MSR form (`HV_X64_MSR_TIME_REF_COUNT`, `HV_X64_MSR_TSC_FREQUENCY`) and reference TSC page form, including reenlightenment behavior under `KVM_SET_CLOCK`. Guest stages walk enabling guest OS ID, reading/validating clocks, enabling/disabling TSC page, and checking whether `KVM_SET_CLOCK` updates or preserves page fields depending on reenlightenment state; host mirrors some checks via `vcpu_get_msr()`. Depends on Hyper-V CPUID setup, clocksource/TSC stability, and direct memory sharing for the TSC page. Risks are timing sensitivity and heavy stage coupling, but the staged ucalls make the host/guest protocol explicit.
