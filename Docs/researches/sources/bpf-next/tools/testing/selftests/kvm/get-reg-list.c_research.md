# Research: sources/bpf-next/tools/testing/selftests/kvm/get-reg-list.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/get-reg-list.c`
Purpose: regression checker for `KVM_GET_REG_LIST`, comparing the current vCPU register list to architecture-specific blessed lists and optionally printing discovered sets. Important symbols: weak hooks (`check_supported_reg`, `filter_reg`, `print_reg`, `check_reject_set`, `finalize_vcpu`), config composition via `vcpu_configs[]`, `run_test()`, and per-register get/set/reject verification. Dependencies/integration: relies on external `vcpu_reg_list` definitions, forks per config to isolate failures/skips, and arm64-specific `prepare_vcpu_init()` feature enablement. Risks/study notes: “new registers” are informational, but missing blessed registers are failures; set testing only writes back read values because many registers have constrained write semantics; filtered registers are intentionally excluded from blessed comparisons.
