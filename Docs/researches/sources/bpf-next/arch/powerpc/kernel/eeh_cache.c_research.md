# Research: sources/bpf-next/arch/powerpc/kernel/eeh_cache.c

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh_cache.c`
- Purpose: maintains an interrupt-safe PCI address-to-`eeh_dev` cache for EEH, using an `rb_root` of `struct pci_io_addr_range` keyed by `[addr_lo, addr_hi]`.
- Important symbols: `eeh_addr_cache_get_dev()` does locked lookup; `eeh_addr_cache_insert_dev()`/`eeh_addr_cache_rmv_dev()` populate/remove BAR and ROM ranges; `eeh_addr_cache_show()` exposes contents through debugfs.
- Configuration/dependencies: depends on PCI resource helpers, `pci_dev_to_eeh_dev()`, EEH device state (`edev->pe`), rbtree, spinlocks, and debugfs (`DEFINE_SHOW_ATTRIBUTE`, `debugfs_create_file_unsafe`).
- Integration role: only caches devices with EEH enabled, so recovery code can map an MMIO/PIO address back to the affected EEH device quickly from interrupt context.
- Risks: overlapping ranges only emit `pr_warn()` and reuse an existing node; removal restarts full-tree scans and is intentionally expensive; insertion allocates with `GFP_ATOMIC` under the spinlock; the public lookup API takes `unsigned long` while stored bounds are `resource_size_t`.
- Study notes: BAR filtering ignores non-IO/non-MEM resources and sentinel values (`0`, `~0`); the tree is range-partitioned rather than exact-keyed.
