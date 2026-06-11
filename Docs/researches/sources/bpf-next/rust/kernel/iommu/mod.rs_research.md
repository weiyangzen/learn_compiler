# Research: sources/bpf-next/rust/kernel/iommu/mod.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/iommu/mod.rs`
- Purpose: top-level IOMMU support namespace.
- Important symbols: `pub mod pgtable`.
- Dependencies/integration: just exposes page-table functionality.
- Risks/study notes: no logic here; real contracts are in `pgtable.rs`.
