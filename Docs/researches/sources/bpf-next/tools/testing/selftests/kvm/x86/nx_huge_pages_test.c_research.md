# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nx_huge_pages_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nx_huge_pages_test.c`
Userspace half of the NX hugepage split/reclaim test. It creates a HugeTLB-backed memslot spanning three 2 MiB regions, maps them with 2 MiB or 4 KiB guest mappings depending on TDP, fills with `RET`, and steps a guest through read/execute/read phases to assert `pages_2m` and `nx_lpage_splits` stats before and after reclaim, with an optional per-VM disable path via `__vm_disable_nx_huge_pages()`. Depends on `KVM_CAP_VM_DISABLE_NX_HUGE_PAGES`, module reclaim behavior, HugeTLB availability, and external setup from the wrapper script. Risk is high environmental coupling; the magic-token gate explicitly warns against standalone execution.
