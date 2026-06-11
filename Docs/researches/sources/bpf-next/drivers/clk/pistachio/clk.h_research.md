# Research: sources/bpf-next/drivers/clk/pistachio/clk.h

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pistachio/clk.h`
- Purpose: local data model and macros for describing Pistachio clocks and providers.
- Important symbols: descriptor structs/macros (`GATE`, `MUX`, `DIV`, `DIV_F`, `FIXED_FACTOR`, `PLL`, `PLL_FIXED`), `struct pistachio_pll_rate_table`, `enum pistachio_pll_type`, `struct pistachio_clk_provider`.
- Dependencies: generic `clk-provider.h`.
- Integration role: shared contract between topology code and helper/PLL implementations.
- Risks: topology arrays depend on string-based parent linkage and ID alignment with dt-bindings.
- Study notes: the descriptors are simple enough that most Pistachio clock topology is declarative data rather than imperative setup code.
