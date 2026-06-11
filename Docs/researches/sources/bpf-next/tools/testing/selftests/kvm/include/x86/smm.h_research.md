# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/smm.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/smm.h`
- Purpose: tiny SMM test interface defining SMRAM sizing/memslot conventions plus `setup_smram()` and `inject_smi()`.
- Dependencies/integration: built on `kvm_util.h`; tests can prepare an SMI handler payload and trigger SMM entry. Risk/study: slot and size constants are part of the test contract and should align with any guest handler assumptions.
