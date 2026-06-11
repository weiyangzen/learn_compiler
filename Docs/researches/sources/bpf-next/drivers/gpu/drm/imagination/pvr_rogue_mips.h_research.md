# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_mips.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_mips.h`
- Purpose: central ABI-style header for Rogue MIPS firmware memory layout, MIPS TLB/PTE encoding, remap layout, boot data, crash-state capture, and debug/perf-counter constants.
- Important symbols: page-size/log2 macros, `ROGUE_MIPSFW_LOG2_PAGETABLE_SIZE_*()`, EntryLo bitfields, remap/trampoline macros, boot/data/code remap bases, `struct rogue_mipsfw_boot_data`, `struct rogue_mips_tlb_entry`, `struct rogue_mips_remap_entry`, `struct rogue_mips_state`.
- Dependencies: Linux bit/type headers plus `pvr_rogue_mips_check.h`; several macros depend on `pvr_dev->fw_dev.fw_heap_info`.
- Integration role: consumed by firmware boot/setup and MIPS VM code to build page tables, map firmware heaps, exchange bootloader configuration, and decode captured MIPS fault/debug state.
- Risks: layout/offset changes are effectively ABI breaks; many constants assume 4K page granularity and fixed remap windows; physical-bus-width variants change PFN mask/cache policy and are easy to misuse.
- Study notes: note the split between wrapper remap regions and permanent mappings; trampoline macros exist specifically to avoid wrapper remapping “sensitive” physical addresses.
