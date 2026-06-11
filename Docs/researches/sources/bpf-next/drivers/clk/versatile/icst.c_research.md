# Research: sources/bpf-next/drivers/clk/versatile/icst.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/icst.c`
Pure math/support code for ICST307/ICST525 devices. It exports the chip-specific `s2div` and `idx2s` tables, `icst_hz()` to compute output frequency from VCO settings, and `icst_hz_to_vco()` to search for the closest valid divider tuple within the parameter constraints. Integration role: reusable numeric backend for `clk-icst.c` and board wrappers. Study note: the search is exhaustive but small, and returns a fallback initialized from max divisors if nothing valid is found.
