# Research: sources/bpf-next/drivers/misc/sgi-xp/xpc_uv.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpc_uv.c`
- Purpose: UV-specific backend for SGI XPC cross-partition communication. It wires UV BIOS/IRQ/GRU message queues into the generic XPC state machine via `xpc_arch_ops_uv`.
- Important symbols: global GRU queues `xpc_activate_mq_uv` and `xpc_notify_mq_uv`; heartbeat cache `xpc_heartbeat_uv`; per-partition UV state in `xpc_partitions[*].sn.uv`; message sizes `XPC_ACTIVATE_MSG_SIZE_UV` / `XPC_NOTIFY_MSG_SIZE_UV`; module param `xpc_mq_node`.
- Core flow: `xpc_init_uv()` creates activate/notify GRU queues, publishes reserved-page metadata, and installs `xpc_arch_ops`. Activate IRQs drive partition/channel control messages; notify IRQs deliver payloads and ACKs. Heartbeat helpers mirror remote liveness through reserved pages.
- Dependencies: UV firmware helpers (`uv_bios_*`, `uv_setup_irq`, `uv_read_global_mmr64`), GRU queue helpers (`gru_create_message_queue`, `gru_send_message_gpa`, `gru_get_next_message`), and generic XPC/XP services (`xp_remote_memcpy`, `xp_expand_memprotect`, `XPC_DEACTIVATE_PARTITION`).
- Risks: retry loops in `xpc_send_gru_msg()` are effectively unbounded on `MQE_QUEUE_FULL`/`MQE_CONGESTION`; several comments mark stale-state/race concerns around activation/reactivation; many state transitions depend on mixed mutex/spinlock ordering; failures often trigger full partition deactivation.
- Notable code smell: `xpc_init_mq_node()` iterates `for_each_cpu(cpu, ...)` but passes `nid` rather than `cpu` into `xpc_create_gru_mq_uv()`, which looks like a likely locality/IRQ-targeting bug based on visible code.
- Study notes: follow three paths separately: partition activation (`xpc_handle_activate_mq_msg_uv()`), data path (`xpc_send_payload_uv()` / `xpc_handle_notify_mq_msg_uv()`), and teardown/reset (`xpc_destroy_gru_mq_uv()`, disconnect notification).
