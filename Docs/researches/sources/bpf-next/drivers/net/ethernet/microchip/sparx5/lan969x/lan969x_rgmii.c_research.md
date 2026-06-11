# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_rgmii.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_rgmii.c`
Purpose: configure LAN969x RGMII ports, including clock rate, optional MAC-side delays, GPIO muxing, and MAC tagging behavior. Important symbols: selector macros encode HW-specific values; `lan969x_rgmii_delay_config()` reads DT properties `rx-internal-delay-ps` and `tx-internal-delay-ps`; `lan969x_port_config_rgmii()` is the exported orchestration entry point. Dependencies/integration: uses shared `sparx5_port` config state (`speed`, `vlan_type`, `max_vlan_tags`, `custom_etype`) and HSIO/DEVRGMII register families. Risks/study notes: supported delay values are a small discrete set and invalid DT values fail port config; GPIO selection uses `HSIO_WRAP_XMII_CFG(!idx)`, a detail worth verifying for the two-port RGMII mapping.
