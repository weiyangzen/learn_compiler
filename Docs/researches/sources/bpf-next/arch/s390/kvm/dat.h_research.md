# Research: sources/bpf-next/arch/s390/kvm/dat.h

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/dat.h`
Defines the s390 KVM guest-DAT model: software-visible PTE/CRSTE/PGSTE layouts, table container structs, walk APIs, MMU cache objects, and a large set of helpers for atomic entry replacement, origin decoding, slot/token encoding, and TLB invalidation. This is the core ABI-like header for all guest mapping code in this subset.

Important symbols/configuration:
- Token/empty-hole encodings: `_DAT_TOKEN_*`, `_CRSTE_*`, `_PTE_EMPTY`, `_PMD_EMPTY`.
- Walk contract: `enum dat_walk_flags`, `struct dat_walk_ops`, `struct dat_walk`, `dat_entry_walk()`, `_dat_walk_gfn_range()`.
- Entry representations: `union pte`, `union pgste`, `union pmd/pud/p4d/pgd`, `union crste`, `union skey`, plus constructors `_pte()`, `_crste_fc0()`, `_crste_fc1()`.
- Page-table containers: `struct crst_table`, `struct page_table`; size `static_assert`s make layout correctness critical.
- Fault/memory-cache plumbing: `struct guest_fault`, `struct kvm_s390_mmu_cache`, `kvm_s390_new_mmu_cache()`, alloc/free helpers.
- Atomic update and invalidation helpers: `__dat_ptep_xchg()`, `dat_crstep_xchg_atomic()`, `crdte_crste()`, `idte_crste()`, `pgste_get_lock()/pgste_set_unlock()`.

Dependencies and integration role:
- Pulls in s390 table-bit definitions from `<asm/dat-bits.h>` and TLB ops from `<asm/tlbflush.h>`.
- Used directly by `faultin.*`, `gaccess.*`, and `gmap.*` for page-table walking, guest fault resolution, shadowing, dirty/young tracking, CMMA/storage key handling, and prefix/VSIE notifications.
- Inline helpers encode important invariants shared across the subsystem, especially around large-page vs normal-page handling.

Risks:
- Bitfield unions are architecture-layout-sensitive; mistakes here would corrupt guest mappings or storage-key state.
- Concurrency is subtle: PGSTE locking, atomic CRSTE exchange, and notification-bit preservation must remain consistent with callers.
- Generic macros like `_CRSTE`, `_CRSTEP`, `_CRSTP` improve reuse but make type misuse harder to spot during review.

Study notes:
- Read `union pte`, `union pgste`, and `union crste` first; most later code manipulates these fields directly.
- Track the distinction between hardware bits (`h.*`) and software bits (`s.*`), especially `p`, `i`, `d`, `y`, `sd`, `prefix_notif`, and `vsie_notif`.
- The walk API plus `guest_fault` is the main bridge between translation, fault-in, and gmap linking.
