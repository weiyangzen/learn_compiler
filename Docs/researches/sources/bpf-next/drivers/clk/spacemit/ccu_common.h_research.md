# Research: sources/bpf-next/drivers/clk/spacemit/ccu_common.h

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_common.h`
Purpose: common data structures and helpers shared by all SpacemiT clock types.

Important symbols/configuration: `struct ccu_common` stores base regmaps plus either DDN/MIX registers (`reg_ctrl`, `reg_fc`, `mask_fc`) or PLL registers (`reg_swcr1..3`); `struct spacemit_ccu_data` packages reset-controller name and the onecell clock table; `ccu_read()` and `ccu_update()` centralize regmap access using symbolic register field names.

Dependencies: Linux `clk-provider`, `platform_device`, `regmap`.

Integration role: foundational header that lets PLL, mux/div/gate, and DDN implementations share a uniform `clk_hw` embedding and register-access conventions.

Risks/study notes: the union in `ccu_common` saves space but means each clock type must only use the register members relevant to its macro family; `ccu_read()` ignores the `regmap_read()` return value, so callers assume register access succeeds.
