# Research: sources/bpf-next/include/linux/mlx5/mpfs.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/mpfs.h`
- Purpose: tiny feature gate for MPFS MAC programming support.
- Important symbols: `mlx5_mpfs_add_mac()` and `mlx5_mpfs_del_mac()`.
- Configuration details: behavior is controlled entirely by `CONFIG_MLX5_MPFS`. When disabled, both APIs compile to inline no-op success stubs returning `0`.
- Dependencies: only a forward declaration of `struct mlx5_core_dev` plus `u8 *mac`.
- Integration role: gives callers a uniform API regardless of build configuration, avoiding `#ifdef` at call sites.
- Risks: the stubbed success path can hide missing feature support if callers interpret `0` as “MAC definitely programmed” rather than “feature unavailable but ignored”.
- Study notes: check callers for whether MPFS is optional or security/forwarding-critical. The API uses mutable `u8 *mac`, though it likely semantically consumes a 6-byte address.
