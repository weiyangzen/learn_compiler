# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/sea_to_user.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/sea_to_user.c`
- Purpose: end-to-end test for `KVM_CAP_ARM_SEA_TO_USER`, using real EINJ-injected host memory poison to force a guest SEA, then injecting a synthetic SEA back into the guest.
- Important symbols/config: EINJ sysfs/debugfs paths, page translation helpers (`translate_hva_to_hpa`), SIGBUS skip handler, `guest_code()`, `expect_sea_handler()`, `run_vm()`, and `vm_create_with_sea_handler()`.
- Dependencies/integration: depends on host firmware/kernel EINJ support, hugepage-backed guest memory, `KVM_EXIT_ARM_SEA`, and vCPU event injection for synchronous external aborts.
- Integration role: host injects a recoverable uncorrectable memory error into the guest backing page, runs until KVM exits to userspace with SEA metadata, validates ESR/GVA/GPA fields, then reinjects SEA so the guest exception handler can validate guest-visible state.
- Risks: heavily environment-dependent; tests skip if EINJ or APEI behavior is not suitable, and host APEI claiming SEA diverts control via SIGBUS.
- Study notes: this is one of the more ABI- and platform-sensitive tests in the set; `run_vm()` documents the precise expectations for `kvm_run.arm_sea` fields and `FnV`/GPA-valid behavior.
