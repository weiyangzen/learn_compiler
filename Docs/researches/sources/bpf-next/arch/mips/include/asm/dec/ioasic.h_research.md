# Research: sources/bpf-next/arch/mips/include/asm/dec/ioasic.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic.h`
- Purpose: lightweight access API for the DEC I/O ASIC MMIO block.
- Important symbols/config: global `ioasic_base`, `ioasic_ssr_lock`, inline `ioasic_write/read`, plus IRQ and clocksource init prototypes.
- Dependencies/integration/risk: depends on a pre-mapped `volatile u32 *ioasic_base`; callers pass register offsets in bytes but indexing divides by 4. No barriers are added here, so correctness depends on platform ordering assumptions and surrounding code.
