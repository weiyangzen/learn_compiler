# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_phylink.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_phylink.c`
- Purpose and symbols: phylink MAC/PCS callbacks. It selects the per-port PCS, prepares SerDes mode, applies link-up/down changes into `lan966x_port_config_*`, exposes PCS state/config, and leaves `.mac_config` effectively empty.
- Integration, risks, study notes: this file is the bridge between generic phylink and the switch’s port-config logic. The empty `mac_config` means most substantive programming happens elsewhere; follow `lan966x_port_pcs_set`, `lan966x_port_status_get`, and `lan966x_port_config_up/down` next.
