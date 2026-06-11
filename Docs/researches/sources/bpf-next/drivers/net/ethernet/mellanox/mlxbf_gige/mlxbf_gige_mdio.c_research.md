# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_mdio.c`
Purpose: MDIO bus implementation for BF2/BF3 gateway hardware, including clock-period programming from PLL registers. Important symbols: per-generation `mlxbf_gige_mdio_gw_t[]`, `calculate_i1clk()`, `mdio_period_map()`, `mlxbf_gige_mdio_create_cmd()`, read/write ops, `mlxbf_gige_mdio_probe()`. Dependencies/integration: uses platform resources for MDIO and clock MMIO, exposes a Linux `mii_bus`, and selects BF2/BF3 register layouts from per-generation headers. Risks/study notes: command completion and lock release depend on clearing the GW register after reads/writes; PLL/clock math directly affects MDC timing, so wrong resource selection or stale ACPI tables can break PHY access.
