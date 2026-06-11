# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/feature_msrs_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/feature_msrs_test.c`
Walks KVM’s feature-MSR index list and checks reset/set semantics, quirks, hidden VMX aliases, and quirk disablement via `KVM_CAP_DISABLE_QUIRKS2`. `test_feature_msr()` distinguishes KVM-controlled MSRs, “hidden” VMX control MSRs that userspace must not set directly, the `MSR_IA32_UCODE_REV` special case, and quirked vs non-quirked reset values. Depends on `KVM_CAP_GET_MSR_FEATURES`, feature-MSR list helpers, and disable-quirks capability. Risk is that ABI is intentionally quirky here; the file is mostly codifying and guarding those quirks.
