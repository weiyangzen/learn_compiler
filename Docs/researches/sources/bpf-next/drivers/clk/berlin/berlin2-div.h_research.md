# Research: sources/bpf-next/drivers/clk/berlin/berlin2-div.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-div.h`
- Purpose: map/descriptor definitions and helper macros for Berlin2 divider composite cells.
- Important symbols/configuration: `BERLIN2_DIV_HAS_GATE`, `BERLIN2_DIV_HAS_MUX`, `struct berlin2_div_map`, `struct berlin2_div_data`, and map-construction macros like `BERLIN2_PLL_SELECT`, `BERLIN2_DIV_SWITCH`, `BERLIN2_SINGLE_DIV`.
- Dependencies: only forward declaration of `struct clk_hw` plus Linux `BIT()`/`spinlock_t` types from includers.
- Integration role: metadata contract between SoC description files and `berlin2-div.c`.
- Risks: purely declarative; offset/shift mismatches will misprogram shared composite logic with no compile-time guard.
- Study notes: `BERLIN2_SINGLE_DIV()` is especially useful because it captures the common “all bits in one register” layout seen in later SoC tables.
