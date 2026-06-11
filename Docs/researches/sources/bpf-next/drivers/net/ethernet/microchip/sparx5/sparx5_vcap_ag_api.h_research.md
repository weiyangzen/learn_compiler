# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_ag_api.h

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_ag_api.h`
- Purpose: tiny generated declaration header exporting the Sparx5 VCAP model and statistics objects.
- Important symbols: `extern const struct vcap_info sparx5_vcaps[];` and `extern const struct vcap_statistics sparx5_vcap_stats;`.
- Dependencies: includes `vcap_api.h` for the exported struct definitions.
- Integration role: lets implementation and debug modules bind to the generated model without owning its definitions.
- Risks and study notes: header and `.c` were generated at different times/commit IDs, so consistency depends entirely on the generator pipeline having preserved the same public object contract.
