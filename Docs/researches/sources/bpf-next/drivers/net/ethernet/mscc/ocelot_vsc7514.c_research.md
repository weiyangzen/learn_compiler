# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vsc7514.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vsc7514.c`
- Purpose: Platform driver for the VSC7514/Ocelot switch SoC, handling probe/remove, register target mapping, IRQ setup, per-port creation, devlink/PTP/FDMA integration, and overall chip bring-up.
- Important symbols/configuration: `ocelot_chip_init()` selects `vsc7514_regmap` and regfields; `mscc_ocelot_probe()` maps hardware targets (`SYS`, `REW`, `QSYS`, `ANA`, `QS`, `S0..S2`, optional `PTP`/`FDMA`), sets `vsc7514_vcap_props`, VCAP policer range, and calls `ocelot_init()`; interrupt handlers are `ocelot_xtr_irq_handler()` and `ocelot_ptp_rdy_irq_handler()`.
- Dependencies: Uses devlink, phylink/DSA-side Ocelot helpers, OF resource discovery, regmap/syscon, optional FDMA/PTP subsystems, and exported register tables from `vsc7514_regs.c`.
- Integration role: Top-level hardware instantiation point for the Microsemi switch driver on this chip family.
- Risks: Probe ordering matters: targets and HSIO must exist before `ocelot_init()`, and ports/devlink teardown paths must stay symmetrical. Port count is derived from DT child count, so DT correctness is critical.
- Study notes: Read this alongside `vsc7514_regs.c` and common `ocelot` core code; this file is mostly orchestration, not datapath logic.
