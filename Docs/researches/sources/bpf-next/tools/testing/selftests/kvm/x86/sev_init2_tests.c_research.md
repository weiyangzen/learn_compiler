# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/sev_init2_tests.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/sev_init2_tests.c`
Purpose: validates `KVM_SEV_INIT2` across SEV, SEV-ES, and SNP VM types, including feature and flag validation. Important symbols: `__sev_ioctl()`, `test_init2()`, `test_init2_invalid()`, `test_vm_types()`, `test_flags()`, `test_features()`, and `supported_vmsa_features`. Dependencies/integration: talks directly to `KVM_MEMORY_ENCRYPT_OP` with `struct kvm_sev_cmd`, uses `KVM_X86_GRP_SEV` device attributes, and checks consistency between CPUID and `KVM_CAP_VM_TYPES`. Risks/study notes: feature testing is intentionally conservative via `KNOWN_FEATURES`; supported bits are not assumed to be independently usable, only that unknown bits must fail.
