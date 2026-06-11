# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/match.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/match.c`
- Purpose: compiles kernel `flow_rule` matches into the NFP Flower key/mask wire layout.
- Important symbols/config:
  - Layer compilers: `nfp_flower_compile_meta*`, `compile_port`, `compile_mac`, `compile_mpls`, `compile_tport`, `compile_vlan`, `compile_ipv4/ipv6`, tunnel compilers for GRE/UDP/Geneve.
  - `nfp_flower_compile_flow_match()` is the top-level serializer; it zeros key/mask buffers, appends sections in protocol-layer order, and records tunnel destination state in `nfp_fl_payload`.
  - QinQ behavior is gated by `NFP_FL_FEATS_VLAN_QINQ`; Geneve options are appended only if layer bits request them.
- Dependencies: `main.h` structs, `cmsg.h` match layouts, Linux flow dissector accessors, extack reporting, and tunnel offload list management (`nfp_tunnel_add_ipv4_off()`, `nfp_tunnel_add_ipv6_off()`).
- Integration role: consumes layer/size decisions from `offload.c:nfp_flower_calculate_key_layers()` and produces the byte arrays later wrapped by `offload.c:nfp_flower_xmit_flow()`.
- Risks:
  - Buffer construction is pointer-arithmetic driven; wrong layer sizing elsewhere would corrupt subsequent fields.
  - Tunnel endpoint side effects happen during compilation; failure after IPv4 endpoint insertion does not roll back here and must be handled by caller teardown.
  - Key length enforcement is only at the end via `NFP_FLOWER_KEY_MAX_LW`.
- Study notes: compare this file against the layer-selection logic in `offload.c`; they must stay perfectly aligned on field order and sizes.
