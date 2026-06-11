# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/pmu.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/pmu.h`
- Purpose: x86 PMU event encoding helpers (`RAW_EVENT`), architectural event constants for Intel/AMD, PMU control-bit definitions, errata enum/mask, and small helpers to query errata state.
- Dependencies/integration: used by PMU tests together with x86 CPUID helpers to reason about available counters/events. Risk/study: Intel architectural-event enumeration order is explicitly ABI-like because CPUID support bits are index-based.
