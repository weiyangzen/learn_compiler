# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_64.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_64.h`
Dense Book3S-64 HV/PR/nested-MMU support header. It defines nested guest/rmap structures, HPT size limits, HPTE lock helpers, page-size/LP encoding translators, permission helpers, rmap locking, dirty-bit utilities, transactional-memory checkpoint copy helpers, page-table walkers, nested-v2 entry points, and many HV-only MMU/debug prototypes. Dependencies include bitops, hash MMU constants, feature checks, opcodes, PTE walking, and KVM host types. Risk/study note: many helpers encode POWER7/8/9 HPTE semantics and real-mode concurrency rules; these are performance-critical and correctness-sensitive, especially `try_lock_hpte()`, `compute_tlbie_rb()`, and rmap iteration macros.
