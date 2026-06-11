# Research: sources/bpf-next/arch/mips/include/asm/sibyte/swarm.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/swarm.h`
- Purpose: board-description header for SWARM, LittleSur, and CRhone Sibyte boards.
- Important symbols/configuration: `SIBYTE_BOARD_NAME`, `SIBYTE_HAVE_PCMCIA`, `SIBYTE_HAVE_IDE`, `SIBYTE_DEFAULT_CONSOLE`, plus chip-select/GPIO/IRQ constants for LEDs, IDE, and PCMCIA.
- Integration: gives board support code compile-time feature flags and physical mapping constants instead of runtime probing.
- Risks/study notes: `#ifdef SIBYTE_HAVE_*` depends on macros defined earlier in this same header, so config choice strongly changes available symbols. Physical addresses are board literals, so reuse outside these boards would be incorrect.
