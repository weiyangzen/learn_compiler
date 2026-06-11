# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_pmu_caps_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_pmu_caps_test.c`
Purpose: validates host-controlled `MSR_IA32_PERF_CAPABILITIES` exposure, guest immutability, supported/fungible/immutable bits, and LBR dependency behavior. Important symbols: `union perf_capabilities`, `host_cap`, `immutable_caps`, `format_caps`, guest GP checker `guest_test_perf_capabilities_gp()`, and harness subtests for basic, fungible, immutable, LBR, and unsupported cases. Dependencies/integration: requires PMU enabled and `X86_FEATURE_PDCM`, uses both CPUID mutation and direct MSR programming. Risks/study notes: multi-bit fields (`lbr_format`, `pebs_format`) are validated specially to avoid false positives; the test documents KVM’s distinction between host-native supported formats and zeroing/disabling support.
