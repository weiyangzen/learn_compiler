# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mac.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_mac.c`
- Purpose and symbols: hardware MAC table programming and software shadowing. It covers learn/forget/read/init commands, aging config, CPU-learn helpers, offloaded FDB shadow entries, LAG-related entry migration, and ANA interrupt-driven sync of aged/new entries back to switchdev.
- Integration, risks, study notes: central dependency for bridge/FDB/MDB/LAG code. Visible concerns: some operations poll hardware under `mac_lock`, and `lan966x_mac_lookup` returns either a negative error or a boolean-valid bit, so callers using it as truthy/falsy may conflate failure with “entry exists”.
