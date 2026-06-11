# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/dirty_log_page_splitting_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/dirty_log_page_splitting_test.c`
Tests hugepage splitting/repopulation behavior under dirty logging, especially with eager page split and optional `KVM_CAP_MANUAL_DIRTY_LOG_PROTECT2`. `run_test()` uses `memstress_*` helpers to create a multi-vCPU workload, captures KVM page stats (`pages_4k/2m/1g`), enables dirty logging, optionally clears logs manually, disables logging, and confirms hugepage restoration after repopulation. Dependencies are `memstress.h`, guest mode iteration, KVM stats plumbing, and host kernel parameters `eager_page_split` and `tdp_mmu`. Risks are environment sensitivity and backing-source differences; the code explicitly warns that HugeTLB is the reliable path.
