# Research: sources/bpf-next/tools/testing/selftests/kvm/kvm_create_max_vcpus.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/kvm_create_max_vcpus.c`
- Purpose: host-side selftest for `KVM_CAP_MAX_VCPUS` and `KVM_CAP_MAX_VCPU_ID`; it verifies that a VM can create the reported maximum number of vCPUs starting at ID 0, and also near the max-ID boundary when IDs are sparse.
- Key symbols/deps: `test_vcpu_creation()` uses `vm_create_barebones()`, `__vm_vcpu_add()`, and `kvm_vm_free()` from the KVM selftest library; `main()` queries caps with `kvm_check_cap()`, adjusts FD limits via `kvm_set_files_rlimit()`, and enforces `max_vcpu_id >= max_vcpus` with `TEST_ASSERT`.
- Integration/risk/study notes: this is a pure capability contract test, not a guest execution test. It explicitly preserves old-kernel behavior by falling back from `KVM_CAP_MAX_VCPU_ID` to `KVM_CAP_MAX_VCPUS`. Main risk is host/environment sensitivity if reported caps or FD limits are inconsistent.
