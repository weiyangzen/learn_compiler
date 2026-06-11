# Research: sources/bpf-next/arch/x86/kvm/mmu/page_track.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/page_track.h`
- Purpose: public internal header for page-tracking APIs and config-dependent stubs.
- Important symbols: declarations for memslot allocation/free, GFN add/remove helpers, `kvm_gfn_is_write_tracked()`, and `kvm_page_track_has_external_user()`. The inline `kvm_page_track_write()` first notifies external trackers, then calls `kvm_mmu_track_write()`.
- Dependencies/integration: includes `asm/kvm_page_track.h` and `linux/kvm_host.h`; this header is the linkage point between MMU fault/write emulation and optional external observers.
- Risks: build-time behavior changes materially with `CONFIG_KVM_EXTERNAL_WRITE_TRACKING`; callers must understand that many functions collapse to no-ops in the disabled configuration.
- Study notes: this file is mostly interface shaping; the most important semantic detail is the ordering inside `kvm_page_track_write()`.
