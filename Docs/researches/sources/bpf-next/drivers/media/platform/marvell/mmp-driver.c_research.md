# Research: sources/bpf-next/drivers/media/platform/marvell/mmp-driver.c

Source group: `group-002186-0a832528f715`
Grouped report: `Docs/researches/groups/group-002186-0a832528f715_research.md`

## `sources/bpf-next/drivers/media/platform/marvell/mmp-driver.c`
- Purpose: platform-device frontend for Marvell MMP/Armada integrated camera controllers, including MIPI/DPHY parameter handling and runtime PM clock management.
- Important symbols: `struct mmp_camera`; DPHY calculator `mmpcam_calc_dphy`; IRQ bridge `mmpcam_irq`; probe/remove; runtime/system PM ops; OF match table for `"marvell,mmp2-ccic"`.
- Dependencies: platform resources, optional platform data for MIPI timings and clock dividers, OF graph endpoint matching, runtime PM, several clocks (`axi`, `func`, `phy`, optional `mipi`), and shared `mccic_*` core APIs.
- Integration role: supplies Armada/MMP-specific clocks, DPHY programming, and DT sensor discovery, then hands streaming/control to `mcam-core`.
- Risks: DPHY timing math depends on board-provided `lane_clk`/`dphy` values and can silently misconfigure CSI-2 if pdata is wrong. Probe only uses one remote endpoint and assumes old hardcoded defaults for parallel-bus setups without pdata.
- Study notes: unlike Cafe, this frontend is thin and mostly about clock/PM/DT plumbing. The actual capture behavior still lives in `mcam-core`.
