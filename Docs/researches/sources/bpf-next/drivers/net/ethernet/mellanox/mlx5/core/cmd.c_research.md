# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/cmd.c

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/cmd.c`
- Purpose: full firmware command transport for `mlx5`: mailbox allocation, command queue slot management, polling/event completion paths, timeout recovery, async callbacks, throttling, privileged-UID gating, and debugfs tooling.
- Important symbols/configuration: `struct mlx5_cmd_work_ent` is the live command descriptor tracked in `cmd->ent_arr`. `cmd_alloc_index()` / `cmd_free_index()` manage firmware command slots; `alloc_token()` tags command chains. `cmd_work_handler()` marshals a command into `struct mlx5_cmd_layout`, rings the doorbell, and either polls or waits for EQ completion. `mlx5_cmd_comp_handler()` finalizes completions, copies out mailbox data, handles forced completions/timeouts, and invokes callbacks. Public entrypoints are `mlx5_cmd_do()`, `mlx5_cmd_exec()`, `mlx5_cmd_exec_polling()`, and `mlx5_cmd_exec_cb()`. Initialization/lifecycle run through `mlx5_cmd_init()`, `mlx5_cmd_enable()`, `mlx5_cmd_disable()`, and `mlx5_cmd_cleanup()`.
- Dependencies: tightly coupled to device registers (`iseg->cmd_dbell`, command queue address registers), EQ notifications, DMA pools for mailbox blocks, xarray for privileged UIDs, debugfs, workqueues, semaphores, and many `MLX5_*` mailbox layout macros.
- Integration role: central firmware RPC engine used by nearly every other `mlx5` subsystem. It translates in-memory IFC command buffers into the on-device command queue protocol and normalizes FW status into Linux errors.
- Risks: this is one of the highest-complexity files in the driver. Timeout handling intentionally may leak command resources when FW never completes. There are multiple completion modes (polling, EQ, forced recovery), plus separate throttling semaphores for “expensive” opcodes and unprivileged UIDs. Signature verification and chained-mailbox handling add another failure surface.
- Study notes: follow the lifecycle in order: `cmd_exec()` -> message allocation/copy -> `mlx5_cmd_invoke()` -> `cmd_work_handler()` -> firmware completion -> `mlx5_cmd_comp_handler()` -> `mlx5_cmd_check()`. The distinction between transport delivery status, FW outbox status, and Linux errno is crucial.
