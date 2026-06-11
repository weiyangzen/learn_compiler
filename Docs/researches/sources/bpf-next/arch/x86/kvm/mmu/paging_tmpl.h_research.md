# Research: sources/bpf-next/arch/x86/kvm/mmu/paging_tmpl.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/paging_tmpl.h`
- Purpose: template-expanded implementation of guest page-table walking and shadow fault handling for 32-bit paging, 64-bit paging, and EPT.
- Important symbols: per-type macro layer (`FNAME`, `guest_walker`, `PT_*`), `struct guest_walker`, `walk_addr_generic()`, `update_accessed_dirty_bits()`, `fetch()`, `page_fault()`, `gva_to_gpa()`, and `sync_spte()`.
- Dependencies/integration: heavily coupled to MMU internals, page-fault structs, reserved-bit validation, guest-memory access helpers, dirty/accessed handling, permission checks, shadow-page allocation/linking, MMIO handling, huge-page policy, and fault injection.
- Risks: correctness depends on subtle mode-specific behavior: EPT execute-only semantics, A/D emulation, nested translation via `kvm_translate_gpa()`, stale walk retries, and guest page-table writes racing with KVM’s walk/fault path. The template also mixes user accesses, fault building, and SPTE synchronization in one control flow, making regressions easy.
- Study notes: read this as three layers: per-mode macro definitions, generic page walk, then shadow-page/SPTE population. `walk_addr_generic()` is the core dataflow anchor.
