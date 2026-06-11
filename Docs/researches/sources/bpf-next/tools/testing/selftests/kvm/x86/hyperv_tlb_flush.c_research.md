# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_tlb_flush.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_tlb_flush.c`
Stress-tests Hyper-V TLB flush hypercalls by swapping guest PTEs underneath two worker vCPUs and verifying which CPUs observe the new mapping after each flush variant. The sender cycles through slow/fast `FLUSH_VIRTUAL_ADDRESS_SPACE{,_EX}` and `...LIST{,_EX}` with targeted VP sets, all-processors, and `HV_GENERIC_SET_ALL`; workers continually compare observed test-page contents against per-vCPU expected values using memory barriers. Dependencies are Hyper-V hypercall ABI, guest-visible PTE access via mapped PTE pages, concurrent vCPU threads, and careful ordering with `rmb()/wmb()`. Risk is timing-heavy and architecture-specific, but it directly exercises remote invalidation semantics.
