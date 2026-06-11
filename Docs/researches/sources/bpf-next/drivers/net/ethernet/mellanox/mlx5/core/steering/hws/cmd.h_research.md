# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.h`
- Purpose: declarations and firmware-facing attribute structs for the command layer.
- Important structs: `mlx5hws_cmd_set_fte_attr` and `mlx5hws_cmd_set_fte_dest` model forwarding entries; `mlx5hws_cmd_rtc_create_attr`, `mlx5hws_cmd_stc_create_attr`, and `mlx5hws_cmd_stc_modify_attr` model HWS objects; `mlx5hws_cmd_query_caps` exposes the firmware capability surface consumed across the subsystem.
- Configuration surface: small constants like `WIRE_PORT`, `ACCESS_KEY_LEN`, and extended-destination flags are centralized here.
- Integration role: this header is the contract between high-level steering code and `cmd.c`. Many other files only need these typed attrs rather than raw MLX5 command formats.
- Risks: several unions are wide and overloaded, especially `mlx5hws_cmd_stc_modify_attr`; callers must fill the right union arm to match `action_type`.
- Study notes: this file is valuable for reverse-mapping what higher layers intend to ask firmware to do.
