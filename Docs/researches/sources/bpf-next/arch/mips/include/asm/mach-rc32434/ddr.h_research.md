# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/ddr.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/ddr.h`
Purpose: RC32434 DDR controller register layout and bitfield catalog. Key items are `struct ddr_ram`, `DDR0_PHYS_ADDR`, bank base masks, and detailed field masks/shifts for timing/type/custom control registers; it depends on `u32` and `BIT_TO_MASK()` via `rb.h`. Integration is low-level memory-controller init and tuning; risk is that the header is purely descriptive, so any caller must apply masks/shifts correctly and preserve reserved bits.
