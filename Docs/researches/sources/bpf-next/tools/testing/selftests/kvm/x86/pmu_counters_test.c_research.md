# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/pmu_counters_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/pmu_counters_test.c`
Large Intel PMU ABI/behavior suite covering architectural event counting, general-purpose and fixed counter availability, `PERF_CAPABILITIES` effects, `RDPMC`/`RDMSR`/`WRMSR` behavior, and multiple PMU-version configurations exposed to the guest. Important structure is split between host-side test generators (`test_arch_events()`, `test_gp_counters()`, `test_fixed_counters()`) and guest-side validators that program counters, execute a controlled instruction mix, and compare counts with allowances for known errata. Dependencies are `pmu.h`, Intel architectural PMU enumeration, optional `PDCM`, forced emulation, and KVM PMU enablement. Risks are scope and fragility: it encodes a lot of PMU ABI policy, but it is also one of the strongest executable specs in this subset.
