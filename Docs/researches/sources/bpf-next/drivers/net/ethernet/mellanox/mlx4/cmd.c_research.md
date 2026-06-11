# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cmd.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/cmd.c`
- Purpose: central mlx4 control plane for firmware/HCR commands, PF/VF communication channel handling, mailbox management, event-vs-poll command modes, and a large amount of SR-IOV VF admin policy.
- Important symbols/configuration: command status mappings, `struct mlx4_cmd_context`, `__mlx4_cmd()`, `mlx4_cmd_use_events()/mlx4_cmd_use_polling()`, comm-channel helpers (`mlx4_comm_cmd*`, `mlx4_master_comm_channel`, `mlx4_master_process_vhcr`), mailbox alloc/free, multi-function init/cleanup, and VF configuration entry points (`mlx4_set_vf_mac/vlan/rate/spoofchk/link_state`, stats, SMI control).
- Dependencies/integration: touches nearly every core subsystem via `mlx4.h`, `fw.h`, `fw_qos.h`, RDMA MAD structures, PCI BAR mappings, workqueues, and persistent device state; other files in this subset call into it for resource allocation and command submission.
- Risks/study notes: this file multiplexes low-level transport, virtualization protocol, and policy, so bugs can affect both PF stability and VF isolation; many paths pivot on `MLX4_DEVICE_STATE_INTERNAL_ERROR`; the slave comm-channel protocol is a strict command/toggle state machine, and timeout/error handling escalates into device reset.
