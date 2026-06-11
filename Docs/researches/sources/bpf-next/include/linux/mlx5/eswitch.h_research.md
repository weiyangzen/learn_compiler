# Research: sources/bpf-next/include/linux/mlx5/eswitch.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/eswitch.h`
- Purpose: eswitch/representor interface header for mlx5, defining mode constants, representor operations, metadata encoding helpers, and config-dependent eswitch accessors.
- Important symbols/configuration: `MLX5_ESWITCH_MANAGER(mdev)` checks the capability bit. `struct mlx5_eswitch_rep_ops` defines representor lifecycle and event hooks; `struct mlx5_eswitch_rep` stores per-vport representor state for `REP_ETH` and `REP_IB`. `CONFIG_MLX5_ESWITCH` gates the real metadata/mode API; otherwise callers get inline fallbacks returning legacy mode, zero, `false`, or `NULL`.
- Dependencies: includes `driver.h`, `vport.h`, and `devlink.h`.
- Integration role: this is the handoff layer between mlx5 core/eswitch management and higher-level representor consumers. It also documents how vport identity is encoded into steering metadata registers C0 and C1.
- Risks: the Reg C0/C1 bit layout is compact and easy to misuse; PF/vport/user-data/tunnel/zone fields share fixed-width slices and reserved values. The config-disabled fallbacks are safe to compile against but can hide missing feature support if callers assume real behavior. `mlx5_eswitch_manager_vport()` is documented as valid only for eswitch managers.
- Study notes: the most useful part is the metadata packing commentary. Learn the representor state machine (`UNREGISTERED`/`REGISTERED`/`LOADED`) and the distinction between legacy mode and switchdev/offloads mode, since many call paths branch on those helpers.
