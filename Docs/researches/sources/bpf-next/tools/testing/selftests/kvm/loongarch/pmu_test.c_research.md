# Research: sources/bpf-next/tools/testing/selftests/kvm/loongarch/pmu_test.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/loongarch/pmu_test.c`
- Purpose: end-to-end LoongArch PMU selftest that validates basic event counting and PMI delivery inside a guest.
- Important symbols/config: host capability probes `has_pmu_support()` / `dump_pmu_caps()`, guest paths `guest_pmu_base_test()` and `guest_pmu_interrupt_test()`, guest IRQ handler updating `pmu_irq_count`, VM-side `KVM_HAS_DEVICE_ATTR` check for `KVM_LOONGARCH_VM_FEAT_PMU`.
- Dependencies/integration/risk/study notes: depends on LoongArch PMU CSR definitions, guest exception plumbing, and ucall-based host loop. Risks are hardcoded expectations (`pmnum == 3`, threshold constants, loop-count heuristics) and environment dependence on host PMU/KVM feature enablement. Study it as a concrete example of combining host feature gating with guest CSR validation.
