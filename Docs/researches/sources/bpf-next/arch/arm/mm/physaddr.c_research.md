# Research: sources/bpf-next/arch/arm/mm/physaddr.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/physaddr.c`
- Purpose: Checked virtual-to-physical translation helpers.
- Key symbols/config: `__virt_addr_valid()`, exported `__virt_to_phys()`, exported `__phys_addr_symbol()`. Special-cases `PAGE_OFFSET`, `high_memory`, and `MAX_DMA_ADDRESS`.
- Dependencies/integration: Wraps `__virt_to_phys_nodebug()` / `__pa_symbol_nodebug()` and uses `WARN`/`VIRTUAL_BUG_ON` for misuse detection.
- Risks/study notes: Validation is for linear-map and kernel-image use only; callers using vmalloc/ioremap-like addresses will trigger warnings. The permissive `MAX_DMA_ADDRESS` exception exists for compatibility, not strict correctness.
