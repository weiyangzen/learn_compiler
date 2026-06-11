# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_phylink.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_phylink.c`
- Purpose: phylink MAC/PCS callbacks for selecting PCS, reporting link state, and pushing negotiated settings into Sparx5 port configuration.
- Important symbols: `sparx5_phylink_mac_select_pcs()` chooses PCS only for SerDes-based interfaces; `sparx5_pcs_get_state()` converts hardware status to `phylink_link_state`; `sparx5_pcs_config()` builds a `sparx5_port_config` from advertised abilities.
- Dependencies: phylink/phylink_pcs APIs, `sparx5_get_port_status()`, `sparx5_port_pcs_set()`, `sparx5_port_config()`, and interface classification helpers like `sparx5_is_baser()`.
- Integration role: bridges Linux phylink negotiation to the driver’s internal port/PCS programming model; `sparx5_port_open()` in netdev code relies on these callbacks.
- Risks: `mac_config`/`mac_link_down`/`pcs_aneg_restart` are placeholders, so behavior depends heavily on `pcs_config` and `mac_link_up`; `conf.inband` logic treats both `PHYLINK_PCS_NEG_INBAND_DISABLED` and `_ENABLED` as inband on the PCS side.
- Study notes: `port_conf_has_changed()` is a shallow field comparison used to skip redundant PCS reprogramming; Base-R media is inferred from `advertising` containing `FIBRE` vs defaulting to DAC.
