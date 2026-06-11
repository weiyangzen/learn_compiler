# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/macsec.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/macsec.c`
- Purpose: RoCE-over-MACsec support, mainly tracking GID/IP mappings on offloaded MACsec netdevices and creating/removing MACsec steering rules.
- Important symbols: `struct mlx5_reserved_gids` tracks ambiguous physical-vs-MACsec GID mappings per port index; `struct mlx5_macsec_device` owns per-MACsec-netdev lists of remembered RoCE GIDs and tx/rx rule handles; `get_macsec_device()` is the internal allocator/lookup.
- GID flow: `mlx5r_add_gid_macsec_operations()` intercepts RoCEv2 GID adds, checks MACsec offload, optionally reserves a conflicting physical GID by clearing it with `set_roce_addr(..., NULL, ...)`, installs MACsec steering rules, and records the GID/IP. `mlx5r_del_gid_macsec_operations()` reverses that and restores any reserved physical GID.
- Event flow: `macsec_event()` handles SA add/delete notifications from `mdev->macsec_nh`; SA add replays remembered RoCE GIDs through `mlx5_macsec_add_roce_sa_rules()`, SA delete removes corresponding SA rules. `mlx5r_macsec_init_gids_and_devlist()` allocates `reserved_gids` arrays per port.
- Dependencies/integration: tied into `main.c` via `mlx5r_macsec_init_gids_and_devlist()`, `mlx5r_macsec_event_register()`, and the GID add/del hooks inside `mlx5_ib_add_gid()` / `mlx5_ib_del_gid()`. Depends on net/macsec helpers, RDMA GID cache helpers, and mlx5 MACsec flow-rule APIs.
- Risks: ambiguity handling is subtle; incorrect restore ordering could leave physical GIDs suppressed. `get_macsec_device()` allocates on lookup, so delete paths assume a device record exists and use `WARN_ON`. Cleanup is conditional on all three lists being empty, so stale rule bookkeeping can leak the device wrapper.
- Study notes: this is not generic MACsec support; it specifically patches RoCE GID programming so MACsec-offloaded netdevices get matching steering state.
