# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Makefile

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/Makefile`
Purpose: object composition for mlxsw modules. Important configuration: `mlxsw_core` aggregates core infra and optional hwmon/thermal; separate PCI/I2C bus modules; `mlxsw_spectrum` is a large feature split with optional DCB/PTP; `mlxsw_minimal` is small I2C-only support. Study note: build graph reflects a substantial shared core reused by multiple transports and ASIC generations.
