# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_hv.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_hv.c`
- Purpose: Hypervisor-mode Book3S MMU and HPT management for HV KVM, including guest HPT allocation/reset, faulting in HPTEs, reverse maps/dirty tracking, HPT resize, htab fd export/import, and debugfs inspection.
- Important symbols/config:
  - HPT lifecycle:
    - `kvmppc_allocate_hpt()`, `kvmppc_set_hpt()`, `kvmppc_alloc_reset_hpt()`, `kvmppc_free_hpt()`
    - `kvmppc_mmu_hv_init()` initializes LPID pool assumptions.
  - HV translation/fault handling:
    - `kvmppc_mmu_book3s_64_hv_xlate()`
    - `kvmppc_hv_emulate_mmio()`
    - `kvmppc_book3s_hv_page_fault()`
  - Reverse-map and aging/dirty logic:
    - `kvmppc_rmap_reset()`
    - `kvm_unmap_gfn_range_hv()`
    - `kvmppc_core_flush_memslot_hv()`
    - `kvm_age_gfn_hv()`, `kvm_test_age_gfn_hv()`
    - `kvmppc_hv_get_dirty_log_hpt()`
  - Guest page pin/unpin helpers for VPA and related accesses.
  - HPT resize subsystem:
    - `struct kvm_resize_hpt`
    - `kvm_vm_ioctl_resize_hpt_prepare()`
    - `kvm_vm_ioctl_resize_hpt_commit()`
    - internal `resize_hpt_*` pipeline
  - Userspace HPT export/import:
    - `kvm_vm_ioctl_get_htab_fd()`
    - `kvm_htab_read()` / `kvm_htab_write()`
    - debugfs `htab` reader
  - `kvmppc_mmu_book3s_hv_init()` installs HV MMU ops and SLB sizing.
- Dependencies/integration:
  - Interacts with nearly every HV KVM subsystem: radix-vs-HPT mode, LPIDs, host page tables, memslots/rmaps, MMIO buses, SRCU, workqueues, anon inodes, debugfs, and optional ISA 3.0 HPTE format conversion.
- Risks:
  - Very high concurrency complexity: HPTE lock bits, rmap locks, SRCU, `mmu_setup_lock`, `mmu_lock`, and `mmu_ready` gating all interact.
  - HPT resize rehash must preserve bolted entries and reverse mappings exactly.
  - Read/write htab fd paths expose a migration-like ABI and must keep guest vs host HPTE views consistent.
- Study notes:
  - This is the densest file in the set. Break it into subsystems: HPT allocation, fault path, rmap/dirty aging, resize, and userspace htab access.
  - Pay attention to old/new HPTE format conversion on ISA 3.0 (`hpte_new_to_old_*`, `hpte_old_to_new_*`).
