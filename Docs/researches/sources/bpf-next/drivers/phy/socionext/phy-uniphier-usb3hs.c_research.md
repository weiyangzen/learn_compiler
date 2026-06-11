# Research: sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3hs.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb3hs.c`
- Purpose: HS-PHY half of UniPhier USB3, handling parent/controller clocks, PHY clocks/resets, register tuning, and optional NVMEM trimming.
- Important symbols: trim path via `uniphier_u3hsphy_get_nvparams()` and `trim_func`; `uniphier_u3hsphy_update_config()` either applies trim values or falls back to default HSDISC settings; `uniphier_u3hsphy_set_param()` writes micro-register fields through CFG1 address/data strobes.
- Dependencies/config: named clocks `"link"`, optional `"gio"` for legacy, `"phy"`, optional `"phy-ext"`; resets mirror those names; optional `"vbus"` regulator; NVMEM cells named `"rterm"`, `"sel_t"`, `"hs_i"`.
- Integration role: consumed by USB3 controller/device-tree nodes as the HS portion of the PHY stack.
- Risks/study notes: trim parameters of all-zero are treated as “unprogrammed”, which is explicit behavior. Legacy probe path never initializes `clk_parent_gio`/`rst_parent_gio` for non-legacy devices, yet `init/exit` unconditionally operate on them; unless `clk_prepare_enable(NULL)`/reset helpers tolerate NULL in this kernel branch, this is a notable correctness concern.
