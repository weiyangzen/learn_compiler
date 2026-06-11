# Research: sources/bpf-next/drivers/bus/intel-ixp4xx-eb.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/intel-ixp4xx-eb.c`
- Purpose: configures the Intel IXP4xx expansion bus controller from DT child nodes by programming per-chipselect timing/size registers and then populating children.
- Important symbols: `struct ixp4xx_eb`, `ixp4xx_exp_setup_chipselect()`, `ixp4xx_exp_setup_child()`, `ixp4xx_exp_probe()`, property table `ixp4xx_exp_tim_props[]`.
- Dependencies/integration: relies on syscon/regmap access to shared expansion-bus registers, DT child `reg` tuples, and optional speed/fuse reads on IXP43x.
- Risks/study notes: one child can span multiple chipselect windows; recursion in `ixp4xx_exp_setup_chipselect()` handles this by carving 16MB strides. Property parsing is permissive and leaves boot defaults intact unless overridden, so board behavior can depend on firmware defaults. The probe has no explicit remove path because it mainly programs persistent controller state and populates OF children.
