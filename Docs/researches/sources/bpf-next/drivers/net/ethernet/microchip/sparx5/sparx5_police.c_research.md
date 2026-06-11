# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_police.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_police.c`
- Purpose: programs service policers backed by SDLB/leaky-bucket hardware.
- Important symbols: `sparx5_policer_service_conf_set()` computes `pup_tokens`, `max_pup_tokens`, and threshold from requested rate/burst and the selected SDLB group; `sparx5_policer_conf_set()` currently dispatches only `SPX5_POL_SERVICE`.
- Dependencies: SDLB group metadata from `sparx5->data->ops->get_sdlb_group()`, token conversion helpers from `sparx5_sdlb.c`, and ANA_AC_SDLB register fields.
- Integration role: used by PSFP flow-meter setup in `sparx5_psfp.c` after a suitable SDLB group is selected.
- Risks: unsupported policer types silently return 0 rather than erroring; rate is converted from kbit to bit/s via `* 1000`, so caller units must stay consistent with the rest of the driver.
- Study notes: burst threshold is `DIV_ROUND_UP(burst, g->min_burst)`, so group burst granularity materially affects installed configuration.
