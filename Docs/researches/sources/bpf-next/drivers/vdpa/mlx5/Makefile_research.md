# Research: sources/bpf-next/drivers/vdpa/mlx5/Makefile

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/Makefile`
Build glue for mlx5 vDPA net: adds an include path to `drivers/vdpa/mlx5/core` and links `net/mlx5_vnet.o`, `core/resources.o`, `core/mr.o`, and optional `net/debug.o` into `mlx5_vdpa.o`. The structure makes the subsystem boundaries explicit: core resource/MR management plus a network-specific frontend.
