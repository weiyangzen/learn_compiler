# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/pmu_event_filter_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/pmu_event_filter_test.c`
Purpose: end-to-end selftest for `KVM_SET_PMU_EVENT_FILTER` on x86, covering allow/deny lists, masked events, ioctl validation, fixed-counter filtering, and PMU disable capability behavior. Important symbols: local `__kvm_pmu_event_filter` mirror, `base_event_filter`, `pmc_results`, Intel/AMD guest code paths, masked-event encoders (`INCLUDE_MASKED_ENTRY`/`EXCLUDE_MASKED_ENTRY`), and assertion macros that validate zero vs non-zero PMU counts. Dependencies/integration: built on the KVM selftest harness (`kvm_util.h`, `pmu.h`, `processor.h`), relies heavily on MSR programming and host capability probes such as `kvm_has_cap()`, `kvm_cpu_property()`, and `kvm_pmu_has()`. Risks/study notes: correctness is architecture- and model-sensitive, with explicit Intel/AMD branches, errata accommodation (`BRANCHES_RETIRED_OVERCOUNT`), and assumptions about event encodings; the file is also a useful map of KVM PMU filter ABI expectations, including what invalid inputs are accepted or rejected.
