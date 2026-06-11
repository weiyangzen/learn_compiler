# Research: sources/bpf-next/drivers/mmc/host/dw_mmc-starfive.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc-starfive.c`
- Purpose: StarFive JH7110 adapter adding simple CIU clock-rate handling for DDR modes and sample-phase tuning via `UHS_REG_EXT`.
- Important symbols/config: `dw_mci_starfive_set_ios()`, `dw_mci_starfive_set_sample_phase()`, `dw_mci_starfive_execute_tuning()`, `MAX_DELAY_CHAIN=32`, `STARFIVE_SMPL_PHASE`.
- Dependencies: generic DW platform/core layers, clock framework, MMC tuning helper.
- Integration role: another thin `drv_data` consumer of the shared DW core.
- Risks: tuning only looks for the first continuous valid interval and picks its midpoint; it does not compare multiple windows. `set_ios()` only special-cases DDR timing and otherwise leaves divider handling to the internal controller path.
- Study notes: conceptually similar to other phase-sweep drivers, but using 32 delay-chain steps encoded directly in the controller register.
