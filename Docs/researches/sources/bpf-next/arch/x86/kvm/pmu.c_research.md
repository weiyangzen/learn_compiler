# Research: sources/bpf-next/arch/x86/kvm/pmu.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/pmu.c`
- Purpose: full PMU virtualization core for x86 KVM, including host capability discovery, vendor-op dispatch, perf-backed vPMC programming, mediated PMU support, PMI delivery, event filtering, counter emulation, RDPMC/MSR handling, and guest PMU context load/put.
- Important symbols: global caps (`kvm_host_pmu`, `kvm_pmu_cap`), ops plumbing (`kvm_pmu_ops_update()`), capability init (`kvm_init_pmu_capability()`), perf overflow path, PMC lifecycle (`pmc_reprogram_counter()`, `pmc_pause_counter()`, `pmc_resume_counter()`, `pmc_write_counter()`), filter machinery (`prepare_filter_lists()`, `kvm_vm_ioctl_set_pmu_event_filter()`), vCPU PMU lifecycle (`kvm_pmu_refresh()`, `kvm_pmu_handle_event()`, `kvm_pmu_cleanup()`), and mediated PMU load/put.
- Dependencies/integration: tightly coupled to Linux perf, vendor-specific PMU ops, LAPIC PMI delivery, KVM requests (`KVM_REQ_PMU`, `KVM_REQ_PMI`), guest CPUID/MSR exposure, SRCU-protected event filters, and optional VMware backdoor pseudo-PMCs.
- Risks: reprogramming races are explicitly handled through `reprogram_pmi` bitmaps; mediated and perf-backed modes have different invariants; filter semantics are subtle because include/exclude matching is based on event select plus masked umask, not full raw config. Counter state is split between software emulation and perf accumulation, which is easy to misread.
- Study notes: separate the file into four concerns when reading: capability/ops setup, PMC perf-event lifecycle, event filtering, and guest architectural interfaces (`RDPMC`, MSRs, PMI).
