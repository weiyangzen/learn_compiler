# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.c`
Purpose: thin wrappers around mlx5 firmware command mailbox operations needed by the RDMA driver.

- Important symbols: `mlx5r_cmd_query_special_mkeys()`, `mlx5_cmd_query_cong_params()`, `mlx5_cmd_destroy_tir/tis/rqt()`, transport-domain alloc/dealloc, `mlx5_cmd_attach_mcg()/detach_mcg()`, `mlx5_cmd_xrcd_alloc()/dealloc()`, `mlx5_cmd_mad_ifc()`, `mlx5_cmd_uar_alloc()/dealloc()`, `mlx5_cmd_query_vuid()`.
- Configuration/details: many commands take `uid`, reflecting shared-resource or per-vHCA scoping; special mkeys are capability-gated and cached in `dev->mkeys`.
- Dependencies: mlx5 command macros/types (`MLX5_SET/GET/ADDR_OF`, `MLX5_ST_SZ_*`), core command executors (`mlx5_cmd_exec_in/out/inout`), RDMA types for multicast GIDs and MAD payloads.
- Integration role: centralizes firmware command formatting so higher-level mlx5 IB code can manipulate hardware objects without open-coding mailbox layouts.
- Risks: mailbox structs are ABI-sensitive; incorrect field selection or UID use breaks hardware object ownership; `mlx5_cmd_mad_ifc()` allocates request/response buffers dynamically and branches on SMI vs native port numbering.
- Study notes: these helpers are intentionally small; most logic is choosing command opcode and packing fields. `query_special_mkeys` and `mad_ifc` are the most behaviorful pieces here.
