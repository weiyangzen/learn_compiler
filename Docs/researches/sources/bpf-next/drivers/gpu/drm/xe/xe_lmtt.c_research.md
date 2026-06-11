# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lmtt.c`
- Purpose: PF-side manager for Local Memory Translation Tables used to virtualize VRAM access for SR-IOV VFs.
- Key symbols: `xe_lmtt_init()` selects 2-level vs multi-level ops and allocates the root directory; `xe_lmtt_init_hw()` programs LMEM config registers; `xe_lmtt_prepare_pages()/populate_pages()/drop_pages()` manage per-VF table trees; `xe_lmtt_invalidate_hw()` coordinates GT and MERT TLB invalidation.
- Dependencies/configuration: requires `CONFIG_PCI_IOV`, PF mode, pinned VRAM BOs, `xe_map` writes into page tables, platform-specific `lmtt_ops`, GuC TLB invalidation, and optional root-tile MERT invalidation.
- Integration role: bridges software-managed per-VF page tables with hardware LMEM directory pointers after reset and after VF mapping updates.
- Risks/study notes: allocation is recursive and error unwinding in `__lmtt_alloc_range()` / `lmtt_alloc_range()` does not visibly free partially created child tables, so partial-tree leaks are a code path worth auditing; page table memory is required to live in VRAM and uses encoded physical offsets, so alignment assumptions are critical.
