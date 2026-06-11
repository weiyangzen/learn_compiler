# Research: sources/bpf-next/arch/x86/include/asm/vga.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vga.h`
Purpose: x86 VGA framebuffer access helpers with memory-encryption awareness. Important symbols: `VGA_MAP_MEM(x, s)` translating physical VGA memory through `phys_to_virt()` and conditionally calling `set_memory_decrypted()`, plus trivial `vga_readb`/`vga_writeb` macros. Dependencies: `asm/set_memory.h` and `CONFIG_AMD_MEM_ENCRYPT`. Integration role: lets generic VGA code access legacy videoram directly while handling AMD SME/SEV decrypted mappings. Risks: the mapping helper assumes direct virtual mapping of the physical range and mutates page encryption attributes over `s >> PAGE_SHIFT`, so size/page alignment must already be sensible.
