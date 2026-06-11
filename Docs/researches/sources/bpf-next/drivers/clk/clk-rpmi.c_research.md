# Research: sources/bpf-next/drivers/clk/clk-rpmi.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-rpmi.c`
- Purpose: mailbox-based clock driver for the RISC-V RPMI clock service, discovering clocks dynamically and controlling them through message exchanges.
- Key symbols/config: `struct rpmi_clk_context`, `struct rpmi_clk`, discrete vs linear rates in `union rpmi_clk_rates`, message structs for attribute/rate/config RPCs, and `rpmi_clk_enumerate()` which builds each `clk_hw`.
- Dependencies/integration/risks: depends on RPMI mailbox helpers, validates protocol/service versions, queries maximum message size, enumerates all clocks, and exports them through a onecell provider; `recalc_rate()` returns transport/protocol errors through an `unsigned long` API, which can produce bogus large rates; the multi-message supported-rate fetch path is subtle and worth checking carefully.
