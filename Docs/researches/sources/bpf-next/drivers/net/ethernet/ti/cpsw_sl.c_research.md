# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.c`
- Hardware abstraction for the CPSW “sliver” MAC submodule, normalizing per-SoC register maps and supported MACCONTROL feature bits, and providing reset/idleness helpers plus register read/write wrappers.
- Important symbols: register maps `cpsw_sl_reg_map_*`, device match table `cpsw_sl_id_match`, `cpsw_sl_get`, `cpsw_sl_reset`, `cpsw_sl_ctl_set/clr/reset`, and `cpsw_sl_wait_for_idle`.
- Integration/risk notes: unsupported registers are handled as logged no-ops via `CPSW_SL_REG_NOTUSED`, which keeps callers simple but can hide missing-feature assumptions unless logs are watched. `idle_mask` differs by hardware generation, so link-stop/reset paths depend on correct device-ID selection.
