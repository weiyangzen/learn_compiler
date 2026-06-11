# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_gre.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_gre.c`
Purpose: GRE/NVGRE tunnel plugin for encapsulation and decapsulation matching. Key symbols: `mlx5e_tc_tun_can_offload_gretap()`, GRE header generator rejecting checksum/sequence features, `mlx5e_tc_tun_parse_gretap()`, and exported `gre_tunnel`. Dependencies/integration: relies on generic tunnel selection plus mlx5 misc match fields for GRE protocol/key. Risks/study notes: offload scope is narrow by design: only Ethernet-over-GRE, optional key, no GRE checksum/sequence generation, and match level is L3 rather than L4.
