# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/cmd.c`
- Purpose: thin firmware-command layer for HWS objects and related flow-table resources.
- Coverage: creates/modifies/destroys flow tables, flow groups, FTEs, forward tables, RTCs, STCs, STEs, definers, header-modify arguments/patterns, packet reformat contexts, SQ state, generated WQEs, and queried capabilities/GVMI.
- Important translation/packing: `hws_cmd_dest_type_to_ifc_dest_type()` maps software destination enums to IFC values; `hws_cmd_stc_modify_set_stc_param()` serializes the large `mlx5hws_cmd_stc_modify_attr` union into firmware-specific `stc_param` layouts; `mlx5hws_cmd_set_fte()` builds variable-length destination lists with optional extended data.
- Capability discovery: `mlx5hws_cmd_query_caps()` issues multiple `QUERY_HCA_CAP` opmods and populates a large capability struct used by context setup, definer construction, and matcher sizing. It also records FW version and ECPF state.
- Dependencies/integration: heavily tied to MLX5 command macros/structures (`MLX5_SET/GET`, IFC enums, command opcodes) and to higher-level steering code via the attribute structs from `cmd.h`.
- Risks: this file is ABI-sensitive; every field write mirrors firmware layout exactly. Several paths return generic `-EINVAL` on poll/command issues, which can hide more specific causes upstream. `hws_cmd_dest_type_to_ifc_dest_type()` warns and returns zero for unsupported types, so callers must avoid unsupported enum values.
- Study notes: this is the hardware boundary. For behavior questions, first find the corresponding attr struct in `cmd.h`, then the setter here, then its caller in action/matcher/context code.
