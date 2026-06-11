# Research: sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.h`
- Purpose: small Intel PMU header exposing perf-capability helpers and the per-vCPU LBR descriptor used by VMX PMU code.
- Important symbols: `vcpu_get_perf_capabilities()` gates on guest `X86_FEATURE_PDCM`; `fw_writes_is_enabled()` checks `PERF_CAP_FW_WRITES`; `struct lbr_desc` carries discovered LBR layout, backing `perf_event`, and whether LBR MSRs are currently passthrough.
- Dependencies/config: depends on guest CPUID feature helpers and kernel perf types. `extern struct x86_pmu_lbr vmx_lbr_caps` is provided elsewhere.
- Integration role: shared contract between VMX PMU code and VMX vCPU state; notably, `pmu_intel.c` stores `lbr_desc` inside VMX-private per-vCPU state.
- Risks: helpers return zero/false if the feature bit is absent, so call sites must treat “no capability” distinctly from “capability present but disabled”.
- Study notes: read this before `pmu_intel.c`; it explains why TDX/feature gating is so pervasive in the PMU implementation.
