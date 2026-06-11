# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_hwmon.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_hwmon.c`
- Purpose: hwmon exposure for temperature and power sensors backed by NSP sensor reads.
- Important symbols/config: fixed thresholds `NFP_TEMP_MAX`, `NFP_TEMP_CRIT`, `NFP_POWER_MAX`; `nfp_hwmon_read()` gates visibility on `pf->nspi->sensor_mask`; `nfp_chip_info` defines one temp channel and three power channels.
- Integration/risk notes: simple wrapper over `nfp_hwmon_read_sensor()` and hwmon registration. Study notes are that unsupported sensors return `-EOPNOTSUPP`, and registration is skipped cleanly when hwmon or NSP sensor info is absent.
