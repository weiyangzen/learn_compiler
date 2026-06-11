# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c`
- Main TC offload glue for representors. It handles direct and indirect flower/matchall/FT/action offloads, neighbor/encap attachment, reoffload triggering, and RX metadata decoding (`mlx5e_rep_tc_receive`) that restores marks/CT/tunnel context before forwarding or GRO.
- Dependencies are broad: eswitch offload core, flow chains, CT, tunnel metadata, sampling, IPsec RX metadata, internal ports, neighbor tracking, and action modules. Important local structures include `mlx5e_rep_indr_block_priv` for indirect block binding. Risks: many topology-dependent support checks, separate ingress/egress/FT flag combinations, and RX metadata interpretation must stay aligned with hardware register packing (`reg_c0`, `reg_c1`, tunnel bits, zone bits).
