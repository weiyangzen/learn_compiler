# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_cmd.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_cmd.c`
- Purpose: wraps mlx5 firmware/devx command construction for the SWS stack.
- Important symbols: query helpers (`mlx5dr_cmd_query_*`), flow-table lifecycle (`create/destroy/query`), modify-header/reformat/definer/general-object commands, flow-group/FTE programming, and steering sync.
- Dependencies: mlx5 command macros (`MLX5_SET/GET/ADDR_OF`), core command execution APIs, eswitch/vport helpers.
- Integration role: the only layer here that knows firmware command layouts; higher layers express intent through typed attr structs.
- Risks: this file is ABI-sensitive: field placement, table type semantics, destination encoding, and extended-destination rules must match firmware exactly; several paths silently rely on capability queries done elsewhere.
- Study notes: `mlx5dr_cmd_set_fte()` is the densest routine: it handles destination encoding, packet reformat attachment, counters, VLAN actions, and vport/vhca ownership flags in one buffer layout.
