# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.c`
Purpose: large action-object implementation for HWS steering. It validates supported action combinations, allocates/fixes up STCs, creates concrete HWS action objects (drop/table/counter/tag/vport/reformat/modify-header/range/sampler/dest-array/etc.), encodes runtime WQE setters, and manages shared common resources.

Important symbols/configuration: `action_order_arr` defines allowed action ordering; `mlx5hws_action_type_str[]` provides enum-to-string mapping; shared STCs are reference-counted in `ctx->common_res.shared_stc`; `mlx5hws_action_alloc_single_stc()` is the key primitive that allocates a pool chunk and programs firmware STC objects, including mirror programming for FDB tables; template processing builds setter functions like `hws_action_setter_modify_header`, `..._push_vlan`, `..._hit`, etc. for later fast rule installation.

Dependencies/integration: deeply tied to HWS internals: pools, patterns, args, definers, forward tables, send queues, context caps, STC firmware commands, FDB mirror semantics, ASO meter objects, and modify-header encoding helpers.

Risks: highly stateful and concurrency-sensitive around `ctx->ctrl_lock`; many action types have special firmware fixups depending on table direction and mirror state; resource lifetimes are complex, especially for shared STCs, shared args, multi-pattern modify-header actions, range tables, and mirror RTC/STC objects; validation is mostly local to HWS/FDB paths and rejects unsupported flag combinations aggressively.

Study notes: there are two distinct phases: object creation/destruction and action-template runtime programming. The runtime setters translate abstract action objects plus per-rule data into STE/WQE fields, while creation time builds firmware-side reusable STC/arg/pattern infrastructure.
