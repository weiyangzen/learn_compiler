# Research: sources/bpf-next/drivers/clk/mmp/clk-apbc.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-apbc.c`
- Purpose/integration: Implements APB peripheral clock prepare/unprepare sequencing for Marvell MMP APBC registers and exposes `mmp_clk_register_apbc()`. The clock type controls functional clock, APB bus clock, optional power bit, and reset deassertion with required delays.
- Important details/risks: Register ordering matters: enable path sets power/FNCLK, delays, sets APBCLK, delays, then clears reset unless `APBC_NO_BUS_CTRL`; disable path clears FNCLK/power before APBCLK. Shared-register locking is optional but important because mux clocks can share the same register; missing locks or wrong flag selection (`APBC_POWER_CTRL`, `APBC_NO_BUS_CTRL`) risks transient peripheral hangs.
