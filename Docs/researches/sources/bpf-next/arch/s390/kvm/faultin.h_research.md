# Research: sources/bpf-next/arch/s390/kvm/faultin.h

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/faultin.h`
Small wrapper header around guest fault-in routines, plus helpers for multi-page acquisition, retry checks, and page release.

Important symbols/configuration:
- Public declarations: `kvm_s390_faultin_gfn()`, `kvm_s390_get_guest_page()`.
- Convenience wrapper: `kvm_s390_faultin_gfn_simple()`.
- `kvm_s390_get_guest_page_and_read_gpa()` reads an `unsigned long` directly from a resolved guest physical address.
- Bulk lifecycle helpers: `kvm_s390_release_multiple()`, `kvm_s390_multiple_faults_need_retry()`, `kvm_s390_get_guest_pages()`.
- Array macros simplify fixed-size call sites.

Dependencies and integration role:
- Includes `dat.h` for `guest_fault`.
- Used heavily in `gaccess.c` and `gmap.c` where page-table walks pin several guest table pages and later must release/retry them coherently.

Risks:
- `kvm_s390_get_guest_page_and_read_gpa()` dereferences host virtual memory from `pfn`; caller must ensure lifetime until release.
- Bulk helpers assume `guest_fault.page` ownership semantics compatible with `kvm_release_faultin_page()`.

Study notes:
- This header encodes standard patterns used by shadow page-table walks: pin N pages, check invalidate sequence, then release as a batch.
- The `_unsafe` vs safe retry distinction maps directly to whether `mmu_lock` is already held.
