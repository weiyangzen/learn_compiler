# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/sev.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/sev.h`
- Purpose: helper layer for SEV/SEV-ES/SNP guests, with policy bits, VM-type predicates, launch/update/finish APIs, guest-memory registration, and a wrapper around the awkward `KVM_MEMORY_ENCRYPT_OP` ioctl ABI.
- Dependencies/integration: depends on PSP SEV UAPI, generic KVM utilities, SVM helpers, and x86 processor definitions; tests use it to create encrypted guests and stage launch data/measurement flows.
- Risks/study: the union overlay in `__vm_sev_ioctl()` exists because the KVM ABI takes an `unsigned long`; that is intentional workaround code and important to preserve. `snp_default_policy()` is runtime-sensitive because it folds in SMT state.
