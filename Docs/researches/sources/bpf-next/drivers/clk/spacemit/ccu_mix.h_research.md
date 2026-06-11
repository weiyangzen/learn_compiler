# Research: sources/bpf-next/drivers/clk/spacemit/ccu_mix.h

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_mix.h`
Purpose: declarative header for mix-style clocks and their configuration fragments.

Important symbols/configuration: configuration structs model gate mask/inversion, fixed factor, mux shift/width, and divider shift/width; macros such as `CCU_GATE_DEFINE`, `CCU_MUX_GATE_DEFINE`, `CCU_MUX_DIV_GATE_FC_DEFINE`, and `CCU_MUX_DIV_GATE_SPLIT_FC_DEFINE` emit fully initialized static `struct ccu_mix` objects; `CCU_PARENT_HW` and `CCU_PARENT_NAME` bridge hardware and firmware parent references.

Dependencies: Linux CCF and `ccu_common.h`.

Integration role: primary authoring surface for SoC clock-tree files. Nearly every non-PLL clock in `ccu-k1.c` and `ccu-k3.c` is created through this macro set.

Risks/study notes: macro parameter ordering is dense and easy to misuse, especially the divider-vs-mux shift arguments and split FC register forms; parent arrays are embedded in static init data, so parent order defines hardware mux values.
