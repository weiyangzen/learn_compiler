# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_mr_tcam.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_mr_tcam.c`
- Purpose: Spectrum-1 multicast-router TCAM backend, maintaining ordered IPv4/IPv6 multicast route tables using `parman` and hardware `RTAR/RRCR/RMFT2` registers.
- Important symbols:
  - `struct mlxsw_sp1_mr_tcam_region` holds per-protocol region state: key type, `parman`, and per-priority buckets.
  - `mlxsw_sp1_mr_tcam_route_replace()` writes IPv4 or IPv6 multicast match/action entries with `RMFT2`.
  - `parman` is used to allocate ordered rule indices by multicast route priority (`SG`, `STARG`, `CATCHALL`) and to move entries during resize/repack.
  - Region allocation/resizing/freeing goes through `RTAR`; compaction/moves go through `RRCR`.
  - `mlxsw_sp1_mr_tcam_init()` creates two separate regions, one per L3 protocol.
- Dependencies: Linux `parman`, Spectrum MR abstractions from `spectrum_mr.h`, AFA action blocks, register access, and ACL resource validity checks (`ACL_MAX_TCAM_RULES`).
- Integration role: installed via `mlxsw_sp1_mr_tcam_ops` in `mlxsw_sp1_init()` to back multicast routing rule programming.
- Risks:
  - Correctness depends on `parman` move callbacks keeping hardware indices synchronized during reordering.
  - Region resize hard-fails above `ACL_MAX_TCAM_RULES`; capacity pressure can block route insertion.
  - IPv4/IPv6 use separate hardware regions, so resource pressure and ordering are per-protocol, not shared.
- Study notes: this file is a clean example of the driver’s pattern for “ordered hardware table + software position manager + per-generation register encoding.”
