# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_div.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_div.h`
Purpose: data structures and macro constructors for divider-based CCU clocks. Important symbols/config: `struct ccu_div_internal`, `struct ccu_div`, and many declaration macros (`SUNXI_CCU_DIV_TABLE`, `SUNXI_CCU_M_WITH_MUX_GATE`, `SUNXI_CCU_M_WITH_GATE`, data/HW/HWS variants). Dependencies/integration: these macros generate the static clock descriptors seen in SoC drivers. Risks/study notes: macro families encode different parent-spec styles (`string`, `DATA`, `HW`, `HWS`), so parent resolution semantics depend on the chosen constructor.
