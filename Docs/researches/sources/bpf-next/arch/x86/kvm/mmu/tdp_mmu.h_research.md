# Research: sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.h`
- Purpose: TDP MMU public internal interface plus helpers for root typing and lockless walks.
- Important symbols: root-type enum, `kvm_tdp_mmu_get_root()`, root-selection helpers (`kvm_gfn_range_filter_to_root_types()`, `tdp_mmu_get_root_for_fault()`), map/zap/age/wrprot/dirty APIs, and `kvm_tdp_mmu_walk_lockless_{begin,end}()`.
- Dependencies/integration: consumers use this header to operate on TDP roots without knowing list/refcount internals; mirrored-vs-direct root selection is surfaced here.
- Risks: naming differs slightly from semantics (`alloc_root(..., bool private)` in prototype vs `mirror` usage in `.c`); callers must pass correct root filters for shared/private address spaces.
- Study notes: this file is mostly routing glue around the larger implementation in `tdp_mmu.c`.
