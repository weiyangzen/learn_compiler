# Research: sources/bpf-next/include/linux/mlx4/cmd.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/cmd.h`
Purpose: command interface definitions for Mellanox `mlx4` devices, including firmware opcodes, mailbox handling, and higher-level command wrappers.

Important symbols/configuration:
- Large opcode enums for initialization, memory/TPT/EQ/CQ/SRQ/QP, multicast, Ethernet, virtualization, debug, stats, and congestion-control commands.
- Timing classes, mailbox size/alignment, port-op modifiers, command transport mode (`WRAPPED` vs `NATIVE`).
- `enum mlx4_rx_csum_mode`, `struct mlx4_config_dev_params`, congestion-control enums, `struct mlx4_cmd_mailbox`.
- Core entry points: `__mlx4_cmd`, convenience wrappers `mlx4_cmd`, `mlx4_cmd_box`, `mlx4_cmd_imm`, mailbox alloc/free, and many VF/admin helpers.

Dependencies: DMA mapping, netlink VF stats/types, `mlx4/device.h`, netdevice. This is a control-plane companion to the larger device header.

Integration role: encapsulates the firmware command mailbox ABI and exposes targeted helpers for SR-IOV, counters, port config retrieval, and communication-channel events.

Risks:
- Opcode numbers are a firmware ABI; any mismatch with device generation or transport mode is fatal.
- `mlx4_cmd_box()` passes `out_param` by value into `__mlx4_cmd`; callers must already have a DMA/mailbox address, not a host pointer.
- Timeouts are command-class dependent but represented as raw `unsigned long`, leaving policy to callers.

Study notes: read this together with `mlx4/device.h` and the firmware command implementation to understand which commands are mailbox-based versus immediate-return.
