# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_phylink.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_phylink.c`
- Purpose: phylink glue between the synthetic PCS/MDIO layer and MAC control hooks.
- Important symbols/config: `fbnic_phylink_select_interface()` maps AUI encoding to Linux `phy_interface_t`; `fbnic_phylink_mac_ops` wires `prepare`, `finish`, `link_up`, and `link_down`; `fbnic_phylink_pmd_training_complete_notify()` advances PMD state from training to send-data after a time-gated stability check.
- Dependencies/integration: consumes `fbnic_mac` hooks, MDIO-backed `xpcs_create_pcs_mdiodev()`, and cached `fbn->aui/fec`; `phylink_pcs_change()` is used to nudge phylink once PMD training completes.
- Risks/study notes: `mac_config()` is empty, so most reconfiguration responsibility lives in firmware/MAC prep rather than phylink callbacks. PMD state transitions rely on memory barriers and `cmpxchg`, worth tracing carefully when studying link flaps.
