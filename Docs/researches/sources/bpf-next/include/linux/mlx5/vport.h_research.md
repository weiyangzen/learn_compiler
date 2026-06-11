# Research: sources/bpf-next/include/linux/mlx5/vport.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/vport.h`
- Purpose: public API for MLX5 vport management across PF/VF/ECPF/uplink contexts.
- Important symbols: `MLX5_VPORT_MANAGER()` capability macro, inline-mode enum, fixed vport-number enum, and a broad set of query/modify APIs for admin state, MAC, MTU, GUIDs, VLANs, promiscuous mode, RoCE enablement, counters, local loopback, multiport affiliation, other-function caps, and VHCA ID.
- Dependencies: includes MLX5 driver/device headers and uses types like `union ib_gid`, `struct mlx5_hca_vport_context`, `enum mlx5_list_type`, and `ETH_ALEN` from elsewhere.
- Integration role: central control surface for NIC virtualization and management-plane features. The macro constrains “vport manager” behavior to Ethernet PFs with the relevant capability bit.
- Risks: many APIs take both `vport` and `other_vport`/`opmod` style selectors, so call-site confusion is plausible. The fixed vport numbering is ABI-relevant and must remain stable. Some helpers return raw `u64` values while most return error codes, so call patterns differ.
- Study notes: separate NIC-vport functions from HCA-vport functions when tracing usage. The multiport affiliation APIs imply cross-device coordination beyond simple per-vport state mutation.
