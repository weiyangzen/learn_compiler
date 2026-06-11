# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/sense.c

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/sense.c`
- Purpose: periodic port-type sensing for devices that support dynamic dual-protocol/dual-port operation.
- Important symbols/configuration: `mlx4_SENSE_PORT()` sends `MLX4_CMD_SENSE_PORT` and validates the returned port type. `mlx4_do_sense_ports()` computes desired per-port types using `sense->do_sense_port[]`, `sense->sense_allowed[]`, `possible_type[]`, and current defaults. `mlx4_sense_port()` is the deferred worker that re-senses, validates with `mlx4_check_port_params()`, applies with `mlx4_change_port_types()`, and requeues itself. `mlx4_start_sense()`, `mlx4_stop_sense()`, and `mlx4_sense_init()` manage lifecycle.
- Dependencies: uses command API (`mlx4_cmd_imm`), `mlx4_priv(dev)->sense`, `port_mutex`, delayed work on global `mlx4_wq`, and port-type validation/change helpers from the rest of `mlx4`.
- Integration role: background maintenance loop that keeps port configuration aligned with detected media/protocol when firmware advertises `MLX4_DEV_CAP_FLAG_DPDP`.
- Risks: reconfiguration is asynchronous and periodic; failures fall back to defaults, so transient sensing errors do not hard-fail but may hide actual link/media changes. Port changes are serialized by `port_mutex`, which is important if other reconfiguration paths exist.
- Study notes: this file is small; the main thing to understand is policy: only AUTO-capable ports that are both enabled for sensing and allowed by firmware are actively probed.
