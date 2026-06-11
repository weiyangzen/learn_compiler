# Research: sources/bpf-next/arch/x86/kvm/mmu/page_track.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/page_track.c`
- Purpose: implements guest page write-tracking for KVM memslots, including KVM-internal tracking and optional external notifier users under `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`.
- Important symbols: `kvm_page_track_write_tracking_enabled()` decides whether per-GFN tracking metadata is needed; `__kvm_write_track_add_gfn()` / `__kvm_write_track_remove_gfn()` bump per-page refcounts, disable/reenable large pages, and write-protect tracked GFNs; `kvm_gfn_is_write_tracked()` is the fast query path; notifier paths use `kvm_page_track_register_notifier()`, `__kvm_page_track_write()`, and `kvm_page_track_delete_slot()`.
- Dependencies/integration: depends on memslot storage `slot->arch.gfn_write_track`, MMU helpers such as `kvm_mmu_gfn_disallow_lpage()`, `kvm_mmu_slot_gfn_write_protect()`, remote TLB flushes, SRCU/hlist infrastructure, and KVM locking (`mmu_lock`, `slots_lock`, `srcu`).
- Risks: refcount storage is `ushort`-bounded and guarded only by `WARN_ON_ONCE`; external enablement intentionally leaks successful per-slot allocations on partial failure until slot teardown; correctness relies on acquire/release ordering around `external_write_tracking_enabled`; TDX VMs explicitly reject external write tracking.
- Study notes: the key behavior is “tracking means force 4K granularity plus write-protect”; external users are callback-driven and lifetime-managed through `kvm_get_kvm()`/`kvm_put_kvm()` and `track_srcu`.
