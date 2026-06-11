# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.c`
- Implements the software side of HTB offload for mlx5e QoS trees. Core state is `struct mlx5e_qos_node` (tree node with `parent`, rate/share/ceil, firmware `hw_id`, Linux `classid`, queue `qid`) and `struct mlx5e_htb` (classid hash, used-qid bitmap, device pointers).
- Main flows: root lifecycle (`mlx5e_htb_root_add/del`), leaf create/delete/convert-to-inner/modify, queue lookup for datapath (`mlx5e_htb_get_txq_by_classid`), and leaf enumeration for SQ management. Depends heavily on `../qos.h`, queue activation helpers, RCU/hash APIs, and firmware node ops like `mlx5_qos_create_*`. Risks: mixed RCU/mutex/bitmask coordination, qid reuse/move logic during delete, non-fatal firmware destroy failures, and rate/ceil conversion edge cases (`bw_share==0` means “>100%/invalid” in practice).
