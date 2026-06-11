# Research: sources/bpf-next/drivers/xen/xlate_mmu.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/xen/xlate_mmu.c`
- Purpose: common MMU helpers for auto-translated Xen guests: remap foreign GFNs into a VMA, unmap them, allocate/map ballooned pages, and remap kernel pages into userspace.
- Dependencies/integration: uses Xen memory hypercalls (`XENMEM_add_to_physmap_range`, `XENMEM_remove_from_physmap`), Xen PFN/GFN translation helpers, balloon allocator APIs, and `apply_to_page_range()`. Risks/study notes: `remap_pte_fn()` updates per-GFN error slots even when the batched hypercall returns partial failure; callers must inspect `err_ptr`, not just the return count.
