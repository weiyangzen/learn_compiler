# Research: sources/bpf-next/rust/kernel/iommu/pgtable.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/iommu/pgtable.rs`
- Purpose: Rust wrapper around `io_pgtable` allocation and page map/unmap operations for IOMMU page tables.
- Important symbols: `prot` flags module; `Config`; `IoPageTable<F>`; `IoPageTableFmt`; concrete format `ARM64LPAES1`; methods `new/new_raw`, `map_pages`, `unmap_pages`, `raw_*`, `ttbr`, `mair`.
- Dependencies/integration: wraps `alloc_io_pgtable_ops/free_io_pgtable_ops` and ops-table callbacks; integrates with `Devres`, device binding, kernel alloc flags, and `PhysAddr`.
- Risks/study notes: mapping/unmapping safety is externalized to the caller because overlap/liveness/TLB discipline cannot be proven in Rust here; the provided flush ops are explicit no-ops, so users must understand that TLB invalidation is delegated elsewhere.
