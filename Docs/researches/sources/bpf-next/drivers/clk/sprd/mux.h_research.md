# Research: sources/bpf-next/drivers/clk/sprd/mux.h

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/mux.h`
- Purpose: mux metadata and declaration macros.
- Important symbols/config: `struct sprd_mux_ssel`, `struct sprd_mux`, `_SPRD_MUX_CLK`, `SPRD_MUX_CLK*` macro families, `hw_to_sprd_mux()`, helper prototypes.
- Dependencies: `common.h`.
- Integration role: standardizes how SoC files encode parent lists, select-bit positions, and optional translation tables.
- Risks: only shift/width/table are modeled, so exotic register semantics must be handled elsewhere.
- Study notes: `_DATA` variants are important in newer SoC files because they let parents be expressed as `clk_parent_data` pointing at local `clk_hw` objects or firmware names.
