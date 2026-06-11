# Research: sources/bpf-next/include/linux/mmu_notifier.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmu_notifier.h`
- Purpose: primary API for MMU notifier subscriptions and interval notifiers used by secondary MMUs/devices to track CPU page-table invalidations.
- Important symbols/config:
  - `enum mmu_notifier_event` defines invalidation reasons such as unmap, clear, protection change, soft-dirty, release, migrate, and exclusive conversion.
  - `struct mmu_notifier_ops` defines classic notifier callbacks: `release`, young-bit operations, invalidate range start/end, arch secondary-TLB invalidation, and notifier object allocation/free.
  - `struct mmu_notifier` is the subscription object with hlist node, ops, owning `mm`, RCU head, and user count.
  - `struct mmu_interval_notifier_ops` plus `struct mmu_interval_notifier` implement address-range tracking with sequence-based retry and optional two-pass invalidation via `struct mmu_interval_notifier_finish`.
  - Under `CONFIG_MMU_NOTIFIER`, exposes registration/get/put APIs, invalidate helpers, range init helpers, sequence helpers (`mmu_interval_read_begin`, `mmu_interval_set_seq`, `mmu_interval_read_retry`, `mmu_interval_check_retry`), and wrappers around notifier presence checks. Non-config stubs compile everything away.
- Dependencies/integration:
  - Depends on `mm_types.h`, `mmap_lock.h`, SRCU, interval trees, and core MM invalidation paths.
  - Critical integration point for KVM, HMM/device memory migration, GPU drivers, IOMMU-like secondary page-table consumers, and any non-CPU TLB management.
- Risks:
  - Start/end invalidation pairing and blockable vs non-blocking semantics are subtle; violating them can corrupt secondary page tables or deadlock.
  - Interval notifier correctness depends on callers pairing sequence reads/retries with their own locks exactly as documented.
  - `release` semantics are strong: secondary MMUs must stop all access before pages can be reused with different cacheability.
- Study notes:
  - The long callback comments are effectively the API contract and are more important than the signatures.
  - Distinguish classic mmu notifiers from interval notifiers: the former are subscription-wide, the latter are VA-range/sequence based.
