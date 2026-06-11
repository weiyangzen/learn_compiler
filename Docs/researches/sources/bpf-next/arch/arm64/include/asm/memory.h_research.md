# Research: sources/bpf-next/arch/arm64/include/asm/memory.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/memory.h`
- Purpose: core arm64 virtual/physical memory layout and translation header, defining kernel VA regions, KASAN shadowing, stack sizing, memory attributes, and virt/phys/page conversions.
- Key symbols/config: major layout constants like `PAGE_OFFSET`, `PAGE_END`, `KIMAGE_VADDR`, `MODULES_VADDR`, `VMEMMAP_*`, `SEGMENT_ALIGN`, attribute indices `MT_*`, tag helpers, `virt_to_phys()/phys_to_virt()`, `page_to_virt()/virt_to_page()`, and `virt_addr_valid()`.
- Integration/risk/study: depends on `page-def.h` and later pulls in `boot.h`, `sections.h`, `sysreg.h`; this file encodes the arm64 kernel address-space contract, so nearly every memory-management consumer depends on its exact arithmetic.
