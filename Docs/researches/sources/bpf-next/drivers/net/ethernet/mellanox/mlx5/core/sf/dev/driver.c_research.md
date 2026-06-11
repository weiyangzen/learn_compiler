# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/driver.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/driver.c`
Purpose: auxiliary driver that probes each discovered SF as its own `mlx5_core_dev`.

Important symbols/configuration: probe allocates a devlink instance, wires child `mlx5_core_dev` fields (`pdev`, BAR address, parent mdev, adev index), runs `mlx5_mdev_init()`, `ioremap()`s the SF interface segment, connects peer devlink, and then calls either `mlx5_init_one_light()` or full `mlx5_init_one()`; remove/shutdown unwind health, unload, and devlink resources.

Dependencies/integration: auxiliary bus, devlink, eswitch-manager detection, core init/uninit entry points, and peer-devlink notifier plumbing.

Risks: probe/remove ordering is sensitive because peer devlink is set before the child devlink is registered; shutdown only unloads and breaks FW waits, while full remove also unmaps/uninitializes.

Study notes: “local SFs do light probe” is the key policy split: SFs under the local eswitch manager avoid full heavyweight bring-up.
