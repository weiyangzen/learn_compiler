# Research: sources/bpf-next/drivers/clk/sprd/ums512-clk.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/sprd/ums512-clk.c`
- Purpose: full Unisoc UMS512 clock tree description for the common clock framework; it models fixed-factor roots, PLL gates/PLLs, mux/div/composite clocks, and many gate domains, then binds them to DT compatibles via `sprd_ums512_clk_ids`.
- Important symbols/configuration: `UMS512_MUX_FLAG` forces no-cache/no-reparent behavior for muxes; `*_desc` objects package each register block; `clk_hw_onecell_data` tables map dt-binding IDs to `clk_hw`; PLL parameterization is encoded in `itable*` arrays and `clk_bit_field f_*[]`; probe path is just `sprd_clk_regmap_init()` then `sprd_clk_probe()`.
- Dependencies/integration: relies on Spreadtrum helper macros/types from `common.h`, `pll.h`, `gate.h`, `mux.h`, `div.h`, `composite.h`, plus `dt-bindings/clock/sprd,ums512-clk.h`; integration is entirely DT-compatible driven, one platform driver serving many MMIO blocks.
- Risks/study notes: this is data-heavy and correctness depends on register offsets/bitfields matching silicon exactly; many clocks are marked `CLK_IGNORE_UNUSED` because firmware/HW DVFS or coprocessors also control them, so accidental gating is a real system risk; there is little runtime logic beyond registration, so review should focus on parent chains, ID table completeness, and whether critical clocks are intentionally ungateable.
