# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_geneve.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_geneve.c`
Purpose: Geneve-specific tunnel plugin implementing capability checks, encapsulation header generation, UDP-port validation, and decap match parsing for VNI/OAM/options. Key symbols/config: `mlx5e_tc_tun_can_offload_geneve()`, `mlx5e_gen_ip_tunnel_header_geneve()`, parsers for VNI and TLV options, `MLX5E_GENEVE_VER`, and exported `geneve_tunnel`. Dependencies/integration: uses mlx5 Geneve TLV support (`mlx5_geneve_tlv_option_add`), generic tunnel UDP parsing, and hardware field-capability checks to populate misc/misc3 match blocks. Risks/study notes: option support is limited and capability-heavy, only default Geneve UDP port is accepted in decap parsing, and custom TLV matching creates HW-side option objects, so cleanup/feature expectations matter.
