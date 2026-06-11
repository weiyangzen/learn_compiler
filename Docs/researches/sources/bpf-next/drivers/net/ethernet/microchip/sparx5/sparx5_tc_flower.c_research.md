# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_flower.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc_flower.c`
- Purpose: full flower offload implementation on top of the Microchip VCAP API, including dissector parsing, keyset selection/templates, action validation/encoding, PSFP action setup, multi-rule expansion, stats, and teardown.
- Important symbols: `sparx5_tc_use_dissectors()` dispatches per-dissector handlers; `sparx5_tc_flower_action_check()` validates action sets and goto rules; `sparx5_tc_select_protocol_keyset()` intersects rule-required and port-supported keysets; `sparx5_tc_flower_replace()/destroy()/stats()` implement the main command paths; template support is in `sparx5_tc_flower_template_*()`.
- Dependencies: VCAP core/client APIs, `vcap_tc` helpers, `sparx5_vcap_impl` port keyset helpers, PSFP/policer code, and Linux flower/tc action structs.
- Integration role: this is the programmable classifier/action engine for TC flower filters across Sparx5 VCAP stages and chains.
- Risks: complexity is high and behavior depends on VCAP stage (`IS0/IS2/ES0/ES2`), port keyset config, and chain topology; some errors use generic codes (`-ENOENT`, `-EPROTO`) after multi-step selection; PSFP resources are attached only to the first rule in a cookie-linked set, so destroy ordering assumptions matter.
- Study notes: `ETH_P_ALL` can expand into multiple hardware rules via wildcarded type/keyset selection; templates simplify keyset selection by pinning a per-chain keyset; VLAN action support is limited to ES0; trap/redirect/mirror support is stage-specific.
