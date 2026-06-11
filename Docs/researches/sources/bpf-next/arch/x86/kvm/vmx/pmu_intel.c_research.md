# Research: sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.c

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/pmu_intel.c`
- Purpose: Intel VMX-side KVM PMU backend. It translates guest RDPMC/MSR accesses into `kvm_pmc` operations, manages fixed/general counters, handles LBR passthrough/emulation, and wires Intel-specific PMU hooks into `intel_pmu_ops`.
- Important symbols: `intel_rdpmc_ecx_to_pmc()` decodes architectural RDPMC `ECX`; `intel_pmu_get_msr()` / `intel_pmu_set_msr()` implement PMU MSR emulation; `intel_pmu_refresh()` derives PMU topology and masks from CPUID/perf capabilities; `intel_pmu_create_guest_lbr_event()` builds a pinned perf event for guest LBR save/restore; `vmx_passthrough_lbr_msrs()` toggles MSR interception based on live host ownership of LBR.
- Dependencies/config: heavily uses generic KVM PMU helpers from `pmu.h`, VMX state via `to_vmx(vcpu)`/`vmx_*`, perf core (`perf_event_create_kernel_counter()`, `perf_get_hw_event_config()`), guest CPUID helpers, and TDX guards (`is_td_vcpu()` disables unsupported paths).
- Integration role: this is the Intel implementation bound through `struct kvm_pmu_ops intel_pmu_ops`, so higher-level KVM PMU code dispatches here for Intel VMX guests and for mediated PMU load/put flows.
- Risks: many semantics depend on host perf capabilities and guest CPUID consistency; LBR passthrough has IRQ-disable windows and state races with host perf reclaim; MSR validation relies on reserved-bit masks built during refresh; TDX guests are intentionally excluded from LBR handling.
- Study notes: trace `intel_pmu_refresh()` first, then `intel_pmu_get_msr()/set_msr()`, then the LBR lifecycle (`*_is_enabled`, `*_create_guest_lbr_event`, `intel_pmu_handle_lbr_msrs_access`, `vmx_passthrough_lbr_msrs`) to understand capability discovery, steady-state emulation, and passthrough transitions.
