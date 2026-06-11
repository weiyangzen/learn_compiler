# Research: sources/bpf-next/arch/x86/kvm/svm/pmu.c

Source group: `group-000939-231462bd4703`
Grouped report: `Docs/researches/groups/group-000939-231462bd4703_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/pmu.c`
- Purpose: implements AMD PMU virtualization hooks for KVM, mainly GP counter/MSR mapping, eventsel handling, CPUID-driven PMU sizing, and mediated PMU global state management.
- Important symbols: `get_gp_pmc_amd()`, `amd_pmu_refresh()`, `amd_pmu_get_msr()/set_msr()`, `amd_is_valid_msr()`, `amd_pmu_ops`.
- MSR mapping: supports legacy K7 `EVNTSEL/PERFCTR` pairs and Family 15h/core PMCs; `get_gp_pmc_amd()` validates both counter index and whether the MSR kind matches counter vs eventsel encoding.
- Feature gating: PMU version and counter count come from guest CPUID features `X86_FEATURE_PERFMON_V2` and `X86_FEATURE_PERFCTR_CORE`; `amd_pmu_refresh()` caps guest-visible counters to `kvm_pmu_cap.num_counters_gp`.
- Write behavior: `amd_pmu_set_msr()` masks reserved bits, stores guest `eventsel`, derives hardware programming with `AMD64_EVENTSEL_GUESTONLY`, and triggers `kvm_pmu_request_counter_reprogram()`.
- Mediated PMU support: `amd_mediated_pmu_load()/put()` swap guest global status/control through AMD global PMU MSRs and clear host-visible overflow state to avoid leakage.
- Dependencies: generic KVM PMU framework, guest CPUID lookup, AMD MSR definitions, host RDMSR/WRMSR helpers.
- Risks/study notes: `amd_is_valid_msr()` mixes explicit range handling with fallback PMC lookup, so counter-count mismatches matter; fixed counters are explicitly unsupported and zeroed; mediated PMU support is only allowed if host PMU capability version is at least 2.
