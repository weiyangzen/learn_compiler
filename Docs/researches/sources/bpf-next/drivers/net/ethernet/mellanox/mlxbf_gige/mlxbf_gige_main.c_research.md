# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_main.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_main.c`
Purpose: platform-driver entrypoint and netdev lifecycle: probe/remove/shutdown, open/stop, MAC initialization, stats export, PHY attachment, and BF2/BF3 link-mode handling. Important symbols: `mlxbf_gige_probe()`, `mlxbf_gige_open()/stop()`, `mlxbf_gige_clean_port()`, `mlxbf_gige_initial_mac()`, `mlxbf_gige_link_cfgs[]`, `mlxbf_gige_netdev_ops`. Dependencies/integration: binds ACPI resources, MDIO bus, PHYLIB, NAPI, IRQs, RX/TX init helpers, and ethtool/netdev ops into one platform netdev. Risks/study notes: `hw_version` indexes `mlxbf_gige_link_cfgs[]` without a local bounds check after probe; open/stop sequencing depends on clean-port reset semantics and cached counter preservation.
