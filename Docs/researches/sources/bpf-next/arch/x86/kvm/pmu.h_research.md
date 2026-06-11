# Research: sources/bpf-next/arch/x86/kvm/pmu.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/pmu.h`
- Purpose: PMU public internal header defining ops, helper macros, PMC lookup, enablement tests, and exported PMU APIs.
- Important symbols: `struct kvm_pmu_ops`, PMC iteration macros, `pmc_read_counter()`, `pmc_is_{gp,fixed,locally_enabled,globally_enabled}()`, `kvm_pmu_request_counter_reprogram()`, `reprogram_counters()`, and intercept helpers like `kvm_need_rdpmc_intercept()`.
- Dependencies/integration: bridges generic PMU code with vendor implementations and `struct kvm_pmu`/`struct kvm_pmc` state stored in `vcpu->arch`.
- Risks: comments warn that `kvm_pmc_idx_to_pmc()` is only for KVM-internal indices, not raw guest RDPMC ECX values. Helper behavior changes with mediated PMU enablement and with whether global control MSRs are exposed.
- Study notes: this header is the best place to learn KVM’s internal PMC indexing scheme before reading `pmu.c`.
