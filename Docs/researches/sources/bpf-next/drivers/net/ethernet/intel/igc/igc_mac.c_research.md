# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.c

Source group: `group-002516-4187c1a56e67`
Grouped report: `Docs/researches/groups/group-002516-4187c1a56e67_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_mac.c`
- Purpose: generic MAC-side hardware control: PCIe master disable, RX address programming, flow control setup, counter clearing, link-up handling, speed/duplex readout, management pass-through checks, and multicast filter programming.
- Important symbols/configuration: `igc_setup_link()` and `igc_config_fc_after_link_up()` implement flow-control negotiation policy; `igc_rar_set()` programs MAC addresses; `igc_check_for_copper_link()` reacts to PHY link changes and ends by calling `igc_set_ltr_i225()`; `igc_update_mc_addr_list()` hashes multicast addresses into `MTA`.
- Dependencies: relies on `hw->mac.ops` and `hw->phy.ops`, MMIO register helpers, N-way pause capability bits, i225 LTR helper, and management-related status registers.
- Integration role: this is the generic MAC behavior layer beneath netdev operations and above device-family-specific PHY/NVM pieces. It ties link state to flow control, multicast filtering, and power/latency configuration.
- Risks/study notes: flow-control resolution is spec-driven but complicated; behavior depends on autoneg outcome, user-requested mode, and `strict_ieee`. `igc_update_mc_addr_list()` rewrites the entire multicast table from the computed shadow state, so callers must provide the full packed list. `igc_check_for_copper_link()` always calls `igc_set_ltr_i225()` on exit, even on error paths, which couples link detection with latency policy.
