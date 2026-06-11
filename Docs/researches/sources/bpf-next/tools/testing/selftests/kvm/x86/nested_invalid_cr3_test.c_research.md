# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_invalid_cr3_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_invalid_cr3_test.c`
Simple nested-entry validity check: L1 intentionally sets L2 CR3 to `-1ull`, expects entry failure, restores original CR3, and expects successful L2 execution ending in `vmcall`/`vmmcall`. VMX checks for `FAILED_VMENTRY | INVALID_STATE`; SVM checks `SVM_EXIT_ERR`. Depends on nested VMX/SVM helpers only. Study note: good small example of vendor-specific nested-entry failure surfaces.
