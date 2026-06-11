# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/health.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/health.c`
- Purpose: detects fatal device health conditions, reports them through devlink health reporters, triggers recovery, and maintains firmware log timestamps.
- Important symbols: sensor helpers (`sensor_pci_not_working`, `sensor_fw_synd_rfr`, `mlx5_health_check_fatal_sensors`), error-state entry (`mlx5_enter_error_state`), SW reset recovery (`mlx5_error_sw_reset`), polling timer (`poll_health`), and reporter creation/work handlers.
- Dependencies: device health buffer MMIO (`dev->iseg`), devlink health reporter APIs, fw tracer/core dump helpers, VSC semaphore operations, PCI status, timeout helpers, and workqueue/timer infrastructure.
- Integration role: periodic polling inspects the health buffer and NIC interface state, reports syndrome changes or missed heartbeats, and escalates fatal conditions to recovery or unload. Reporter ops expose diagnose/dump/recover hooks to userspace.
- Concurrency/state: `dev->state`, `dev->intf_state_mutex`, workqueue items, and `MLX5_DROP_HEALTH_WORK` coordinate whether recovery/reporting is still allowed. Timer-driven polling re-arms itself unless disabled.
- Risks: this code mixes MMIO reads, device-state transitions, and recovery actions; stale PCI access or channel-offline cases are explicitly treated as nonrecoverable in several paths. `print_health_info()` is only meaningful if the syndrome buffer is still readable. PF/VF/ECPF reporters have different dump/recovery capabilities and graceful periods.
- Study notes: the main loop is: detect fatal sensor or repeated missed health counter, snapshot syndrome, report via devlink, and possibly recover by unloading/recovering the device. The health buffer format fields printed here are a useful guide to firmware failure triage.
