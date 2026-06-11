# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/platform_info_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/platform_info_test.c`
Checks `KVM_CAP_MSR_PLATFORM_INFO` gating of guest access to `MSR_PLATFORM_INFO`. Host preloads `MSR_PLATFORM_INFO_MAX_TURBO_RATIO` into the guest MSR, guest first reads successfully when the cap is enabled, then host disables the cap on a sync ucall and guest expects `rdmsr_safe()` to return `#GP`. Depends on the VM capability being mutable after guest creation and on MSR access helpers. Study note: small targeted test for one MSR-specific capability.
