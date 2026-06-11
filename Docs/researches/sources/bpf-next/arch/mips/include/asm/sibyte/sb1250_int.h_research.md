# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_int.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_int.h`
- Purpose: SB1250/112x interrupt-source numbering, masks, and interrupt-mapper/LDT interrupt-format helpers.
- Important symbols: `K_INT_*` source IDs, `M_INT_*` masks, processor pin targets `K_INT_MAP_*`, and LDT interrupt message/vector fields.
- Dependencies: only `sb1250_defs.h`; some sources are pass-gated, and this header models the 64-source SB1250-style mapper rather than the BCM1480 128-source layout.
- Integration role: used by low-level interrupt setup, board IRQ wiring, and any code that maps hardware event numbers into IMR state.
- Risks/study notes: interrupt numbers are compile-time ABI for platform code; conditional inclusion of sources like cycle counters or MAC channel 1 means assumptions about fixed IDs can silently break across chip revisions.
