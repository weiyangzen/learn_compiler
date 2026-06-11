# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_mplsoudp.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_mplsoudp.c`
Purpose: MPLS-over-UDP/bareudp tunnel plugin. Key symbols: `can_offload()`, `generate_ip_tun_hdr()` building UDP + single MPLS shim from `mlx5e_mpls_info`, MPLS parser filling `outer_first_mpls_over_udp` misc2 fields, and exported `mplsoudp_tunnel`. Dependencies/integration: depends on bareudp/MPLS kernel headers and generic tunnel UDP parsing; integrates with generic encap code via the standard vtable. Risks/study notes: parsing is intentionally restricted to the first LSE, `ENC_KEYID` is rejected, and hardware support requires either stateless MPLS-over-UDP or a flex parser bit.
