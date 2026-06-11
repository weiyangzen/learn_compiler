# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_radix.c

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_radix.c`
Implements the radix-MMU side of Book3S HV KVM: guest memory copy helpers, guest radix-tree walking/translation, second-stage page-table population and teardown, radix page-fault handling, dirty/age tracking, and a debugfs dump of the shadow radix page tables.

- Important symbols/configuration:
  - `p9_supported_radix_bits` defines supported radix geometry.
  - `__kvmhv_copy_tofrom_guest_radix()` and wrappers handle guest virtual accesses, with separate pseries hypercall fallback and direct quadrant-based access on bare metal.
  - `kvmppc_mmu_walk_radix_tree()`, `kvmppc_mmu_radix_translate_table()`, and `kvmppc_mmu_radix_xlate()` decode guest radix trees and permissions.
  - `kvmppc_create_pte()` is the core shadow page-table insertion path, including large-page replacement/demotion logic.
  - `kvmppc_book3s_instantiate_page()` and `kvmppc_book3s_radix_page_fault()` connect host faulted PFNs to guest-visible radix mappings.
  - `kvmppc_radix_flush_memslot()`, `kvmppc_hv_get_dirty_log_radix()`, `kvm_age_radix()`, `kvm_test_age_radix()` implement memslot maintenance and dirty/reference accounting.
  - `kvmhv_get_rmmu_info()` reports supported radix geometries/page-size encodings to userspace.
- Dependencies:
  - PowerPC radix MMU helpers (`radix__*`, `mmu_psize_defs`, page-table alloc/free helpers).
  - KVM core APIs (`kvm_read_guest`, memslots, SRCU, dirty logging).
  - Firmware/pseries hooks (`plpar_hcall_norets`, `pseries_rpt_invalidate`, feature flags).
  - Nested/secure guest hooks (`kvmhv_*nest*`, ultravisor/uvmem helpers).
- Integration role:
  - This is the radix backend consumed by the HV core in `book3s_hv.c` for MMU setup, page faults, memslot flushes, and debugfs.
  - It also serves nested-radix cases by maintaining reverse mappings and LPID-aware invalidation.
- Risks:
  - Concurrency is intricate: lockless reads, `mmu_lock`, SRCU, and retry-on-`mmu_invalidate_seq` all interact.
  - `kvmppc_create_pte()` has many race paths around large-page collapse/split and returns `-EAGAIN` deliberately.
  - Guest copy helpers return “bytes not copied”; callers must treat partial copies carefully.
  - Dirty/reference-bit clearing sometimes notes missing TLB flushes inline (`XXX need to flush tlb here?`).
- Study notes:
  - Separate the file mentally into four blocks: guest radix translation, host shadow radix maintenance, fault/dirty handling, and observability/debugfs.
  - The secure-guest branches short-circuit normal shadow-page-table behavior in several paths.
