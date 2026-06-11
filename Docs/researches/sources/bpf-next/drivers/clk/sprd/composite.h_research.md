# Research: sources/bpf-next/drivers/clk/sprd/composite.h

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/composite.h`
- Purpose: data structure and instantiation macros for Spreadtrum composite clocks.
- Important symbols/config: `struct sprd_comp` combines `sprd_mux_ssel`, `sprd_div_internal`, and `sprd_clk_common`; macro families `SPRD_COMP_CLK*`; `hw_to_sprd_comp()`.
- Dependencies: common, mux, and divider headers.
- Integration role: lets SoC files declare large static clock inventories with minimal boilerplate and without hand-writing `clk_init_data`.
- Risks: macro-heavy initialization hides register layout details and can make parent table / bitfield mismatches hard to audit.
- Study notes: `_DATA` variants use `CLK_HW_INIT_PARENTS_DATA`, allowing parent specification through `struct clk_parent_data` instead of plain strings.
