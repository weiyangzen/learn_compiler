# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/trap.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/trap.c`
Purpose: runtime management of devlink packet traps by creating a dedicated receive queue, CQ/NAPI context, and direct TIR, then wiring trap rules to that queue. Key symbols: `mlx5e_trap_napi_poll()`, trap RQ open/close, `mlx5e_create_trap_direct_rq_tir()`, `mlx5e_handle_trap_event()`, and apply helpers for VLAN and DMAC trap IDs. Dependencies/integration: builds on generic RX/TIR helpers from `txrx.h`/`tir.c`, plus fs trap add/remove functions and devlink trap actions. Risks/study notes: only two trap IDs are handled in this file, setup/teardown is multi-step with rollback, and trap reconfiguration is skipped while the netdevice is closed even though core state may persist.
