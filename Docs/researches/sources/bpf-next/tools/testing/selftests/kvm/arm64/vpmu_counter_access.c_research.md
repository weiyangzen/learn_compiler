# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vpmu_counter_access.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vpmu_counter_access.c`
Purpose: validates vPMU event-counter count configuration and guest/userspace access behavior for implemented vs unimplemented counters. Important symbols: PMU accessor helpers for direct and indirect register access, `pmc_accessors[]`, exception harness via `guest_sync_handler()` and `TEST_EXCEPTION`, VM setup via `create_vpmu_vm()`, and host-side tests `run_access_test()`, `run_pmregs_validity_test()`, `run_error_test()`. Dependencies/integration: uses `perf/arm_pmuv3.h`, PMU KVM attrs (`KVM_ARM_VCPU_PMU_V3_SET_NR_COUNTERS`, `..._INIT`, IRQ attr), vgic presence, and a guest sync exception handler for trapped `UNDEFINED` accesses. Risks/study notes: the test distinguishes architectural RAZ bitmap behavior from UNDEFINED direct counter accesses; preservation across `aarch64_vcpu_setup()` reset is explicitly checked; PMCR.N limit comes from the default vCPU state and bounds all later expectations.
