# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec.c`
Purpose: queries and toggles VF IPsec offload capabilities through other-function HCA-cap commands. Important symbols are `mlx5_esw_ipsec_vf_offload_supported()`, support probes for crypto/packet offload, getters that populate `vport->info.ipsec_*_enabled`, and setters that coordinate generic `ipsec_offload`, specific IPsec caps, and auxiliary Ethernet-offload caps like `insert_trailer`; dependencies are vport capability query/set commands and eswitch/VF capability policy. Integration role is devlink/control-plane style capability management for eswitch VFs; risks are firmware-version sensitivity, multi-step enable/disable ordering, and reliance on cached `vport->info` state after partial failures.
