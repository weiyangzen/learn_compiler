# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/s390/ucall.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/ucall.c`
- Purpose: s390 ucall backend that decodes a specific DIAG intercept pattern from `KVM_EXIT_S390_SIEIC`.
- Key symbols: `ucall_arch_get_ucall()`, intercept checks on `icptcode`, `ipa`, and `ipb`, and extraction of the payload pointer from the selected GPR.
- Dependencies/integration: this is the s390-specific transport used by common ucall logic.
- Risks/study notes: the intercept signature is tightly encoded; any change in the guest-side DIAG convention would break decoding here.
