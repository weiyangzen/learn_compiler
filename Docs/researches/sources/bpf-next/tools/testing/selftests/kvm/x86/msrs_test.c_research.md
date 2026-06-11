# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/msrs_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/msrs_test.c`
Broad MSR conformance suite covering reset values, valid writes, reserved-value rejection, unsupported-feature faulting, save/restore list consistency, and optional `KVM_CAP_ONE_REG` access. The central table `msrs[]` defines each MSR’s feature gating, reset/write/reserved values, and whether it is exposed as a KVM-defined reg; guest loops forever over the current `idx`, while host advances `idx`, validates guest sync results, and optionally exercises `KVM_X86_REG_KVM()` / `KVM_X86_REG_MSR()` accessors. Dependencies are extensive: CPUID mutation, `ignore_msrs` host policy, AMD write truncation quirks, and KVM save/restore metadata. Main risk is table staleness as new MSRs or feature semantics are added.
