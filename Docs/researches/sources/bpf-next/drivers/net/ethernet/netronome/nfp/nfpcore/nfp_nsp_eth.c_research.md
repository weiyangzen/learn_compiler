# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_eth.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_eth.c`
- Purpose: parses NSP ETH port tables and applies persistent port configuration updates via NSP ETH-control commands.
- Important symbols/configuration: raw table layout `union eth_table_entry`; port/state/control bitfield masks; translation helpers map raw fields into `struct nfp_eth_table_port`, compute geometry, port type, and link modes; configuration flow uses `nfp_eth_config_start()`, modifies cached raw entries, and commits via `nfp_nsp_write_eth_table()`.
- Dependencies/integration: depends heavily on NSP ABI version checks from `nfp_nsp.h`; used to expose port topology/capabilities and to change enable/configured/FEC/aneg/pause/split settings.
- Risks: many fields are ABI-version-conditional, so older management firmware yields partially populated structs. Configuration writes are whole-table updates after local mutation, so stale reads or concurrent writers would be sensitive. Link-mode reading is best-effort and logged on failure.
- Study notes: this is the concrete implementation behind the public ETH table in `nfp_nsp.h`; it is management-plane state translation rather than datapath code.
