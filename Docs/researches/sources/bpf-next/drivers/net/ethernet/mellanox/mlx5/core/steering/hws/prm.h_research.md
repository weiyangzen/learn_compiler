# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/prm.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/prm.h`
- Purpose: local PRM/IFC ABI definitions for HWS object creation and header modification encoding.
- Important symbols/config: action IDs (`MLX5_MODIFICATION_TYPE_*`), modification fields (`enum mlx5_modification_field`), RTC/STC access/update/reparse modes, header anchors, STC parameter unions, object create command structs, and flow-table modification flags.
- Dependencies/integration: this is the bit-layout reference used by command marshalling, pattern/action encoding, matcher RTC creation, and definer layout code.
- Risks/study notes: highly ABI-sensitive; numeric aliases exist for semantically related fields (`MLX5_MODI_OUT_IP_PROTOCOL` and `MLX5_MODI_OUT_IPV6_NEXT_HDR` share one value), which is convenient but easy to misuse when tracing modify-header programs.
