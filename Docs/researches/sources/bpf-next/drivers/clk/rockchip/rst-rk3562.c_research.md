# Research: sources/bpf-next/drivers/clk/rockchip/rst-rk3562.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3562.c`
Purpose: RK3562 reset ID to bit-position mapping across several CRU domains.

- Important symbols: multiple offset macros (`RK3562_CRU_RESET_OFFSET`, `RK3562_PMU0CRU_RESET_OFFSET`, `RK3562_PMU1CRU_RESET_OFFSET`, `RK3562_DDRCRU_RESET_OFFSET`, `RK3562_SUBDDRCRU_RESET_OFFSET`, `RK3562_PERICRU_RESET_OFFSET`) flatten different register banks into one logical lookup table; `rk3562_rst_init()` registers the table.
- Dependencies: RK3562 reset DT bindings and the generic Rockchip soft-reset layer.
- Integration role: allows one reset controller instance to address resets spanning core, PMU, DDR, sub-DDR, and peripheral CRUs by using encoded offsets.
- Risks: the `base * 4 + reg * 16 + bit` encoding is subtle but essential; mistakes in the bank multiplier would shift entire reset ranges. As with the other tables, array holes would silently map to zero.
- Study notes: this file is a good example of how Rockchip collapses multi-CRU hardware layouts into a single logical reset namespace.
