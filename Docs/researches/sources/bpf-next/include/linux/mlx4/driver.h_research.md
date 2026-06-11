# Research: sources/bpf-next/include/linux/mlx4/driver.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/mlx4/driver.h`
Purpose: public driver-core helpers for `mlx4` auxiliary drivers and event notifiers.

Important symbols/configuration:
- `MLX4_ADEV_NAME` names the auxiliary device family.
- `enum mlx4_dev_event` enumerates catastrophic error, port up/down/reinit, port-management, and slave lifecycle notifications.
- `struct mlx4_adrv` wraps `struct auxiliary_driver` with protocol and flags.
- APIs: auxiliary driver register/unregister, event notifier register/unregister, devlink port lookup.

Dependencies: devlink, auxiliary bus, notifier chains, and `mlx4/device.h`.

Integration role: lets protocol-specific upper layers bind as auxiliary drivers to the `mlx4_core` device and receive asynchronous core events.

Risks:
- Event ordering/locking semantics are not described here; notifier users must inspect implementation before doing heavy work in callbacks.
- `protocol` is an `enum mlx4_protocol` from `device.h`; mismatches here decide which function block binds.

Study notes: this is the narrow extension surface for code outside the immediate core resource-management layer.
