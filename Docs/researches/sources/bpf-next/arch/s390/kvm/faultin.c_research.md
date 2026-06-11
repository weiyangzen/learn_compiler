# Research: sources/bpf-next/arch/s390/kvm/faultin.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/faultin.c`
Provides the main slow-path guest fault-in routine for KVM/s390 gmapped memory and a smaller helper for directly pinning a guest page.

Important symbols/configuration:
- `kvm_s390_faultin_gfn()` resolves a `struct guest_fault` against either a vCPU gmap or a VM gmap.
- Handles `FOLL_WRITE` and optional async page fault setup via `FOLL_NOWAIT` and `kvm_arch_setup_async_pf()`.
- Uses `gmap_try_fixup_minor()` first under `mmu_lock` read side for fast young/dirty faults.
- Uses `__kvm_faultin_pfn()`, `mmu_invalidate_seq`, `mmu_invalidate_retry_gfn_*()`, and `gmap_link()` for the full slow path.
- `kvm_s390_get_guest_page()` is a simpler helper that only pins/resolves the page and populates `guest_fault`.

Dependencies and integration role:
- Central bridge between generic KVM PFN fault-in and s390-specific gmap linking.
- Consumes `guest_fault` and `kvm_s390_mmu_cache` from `dat.h`; invokes `gmap.c` routines to actually install mappings.
- Used by guest access paths (`gaccess.c`) and intercept handlers needing ensured mappings.

Risks:
- Retry logic is subtle: page references must be released on all invalidate races and on all post-link exits.
- Async pfault setup is only valid in vCPU context; the function explicitly rejects pfault attempts without a `vcpu`.
- `rc == -ENOMEM` is handled by topping up MMU cache and retrying; other transient paths return `-EAGAIN`.

Study notes:
- The sequencing around `mmu_invalidate_seq`, `smp_rmb()`, and safe/unsafe retry checks is the core correctness mechanism.
- `guest_fault.valid` is only set once the fault data is safe to consume under the lock.
- The callback embedded in `guest_fault` is executed later by gmap/link or minor-fault fixup logic, not by this file directly.
