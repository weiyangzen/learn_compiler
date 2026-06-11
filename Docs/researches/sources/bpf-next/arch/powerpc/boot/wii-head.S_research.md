# Research: sources/bpf-next/arch/powerpc/boot/wii-head.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/wii-head.S`
Purpose: Wii entry head that sets up MMU/BATs/caches and turns on the front LED before entering common code. Key symbols: `_zimage_start`, BAT/HID0/HID4 programming, `_mmu_off/_mmu_on`. Dependencies: Wii/Broadway memory map and PowerPC BAT model. Role: low-level bootstrap normalization for Wii hardware, including MEM2 mapping. Risks/study: all mappings and the LED MMIO write are platform-specific.
