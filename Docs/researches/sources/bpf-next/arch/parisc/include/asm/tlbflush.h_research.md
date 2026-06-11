# Research: sources/bpf-next/arch/parisc/include/asm/tlbflush.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/asm/tlbflush.h`
Purpose: PA-RISC TLB flush API and policy wrappers.

Important symbols/configuration:
- Declares `flush_tlb_all()`, `flush_tlb_all_local()`, `__flush_tlb_range()`.
- `flush_tlb_range()` pulls `space_id` from `vma->vm_mm->context`.
- `flush_tlb_mm()` currently always falls back to full TLB flush under active configuration.
- `flush_tlb_page()` delegates to `purge_tlb_entries()`.

Dependencies/integration:
- Depends on MM/context code and current-task state.
- Range flushing implementation lives in `cache.c`.

Risks/study notes:
- Comments explicitly note alternative context-switch-based strategy is broken.
- `BUG_ON(mm == &init_mm)` documents unsupported kernel-mm usage.
