# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.h

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh71x0.h`
- Purpose: generic data-model/macro header for StarFive JH71x0 clock tables.
- Important symbols/configuration: register bit definitions (`JH71X0_CLK_ENABLE`, mux/div/fraction fields), fractional divider limits, `struct jh71x0_clk_data`, macro constructors `JH71X0_GATE`, `__DIV`, `GDIV`, `FDIV`, `__MUX`, `GMUX`, `MDIV`, `__GMD`, `__INV`, plus runtime structs `jh71x0_clk` and `jh71x0_clk_priv`.
- Dependencies/integration: table macros are the DSL used by all StarFive clock drivers in this subset.
- Risks/study notes: the `max` field is overloaded as both capability bitmap and divider bound; understanding `starfive_jh71x0_clk_ops()` requires reading these encodings together.
