# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-mux.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-mux.c`
Purpose: UniPhier mux-clock implementation with arbitrary mask/value encodings per parent choice. `set_parent()` writes the indexed mask/value pair via `regmap_write_bits`, and `get_parent()` scans all parents to find the first matching encoded state. Integration role: used for the SD selectors and SoC-glue muxes declared in UniPhier data files. Dependencies are `regmap` and generic mux rate determination. Risks/study notes: unlike bitfield-based muxes, this relies on per-parent masks that may overlap; ambiguous tables would make `get_parent()` return the first match.
