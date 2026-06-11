# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.h

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.h`
- Purpose: Sparx5-specific VCAP constants and selector enums shared between implementation and debug code.
- Important symbols: lookup-count macros (`SPARX5_*_LOOKUPS`), chain-ID ranges (`SPARX5_VCAP_CID_*`), `struct sparx5_vcap_inst`, selector enums for IS0/IS2/ES0/ES2 key programming, `SPX5_TPID_SEL`, and exported keyset helper prototypes.
- Dependencies: `vcap_api.h` and `vcap_api_client.h` for VCAP core types.
- Integration role: defines the software-visible encoding contract for register programming and rule-chain-to-lookup mapping.
- Risks and study notes: selector enum numeric values are effectively hardware ABI; CID range macros define lookup partitioning logic used throughout `sparx5_vcap_impl.c`, so off-by-one mistakes here would misroute rules across lookups.
