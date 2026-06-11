# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.c`
- Purpose: creates TCP flow-steering tables used by acceleration features, notably kTLS RX, to steer specific socket 4-tuples into dedicated TIRs.
- Important symbols: `mlx5e_accel_fs_add_sk()` installs per-socket IPv4/IPv6 TCP rules; `mlx5e_accel_fs_tcp_create()/destroy()` manage flow tables; helper builders set exact outer-header matches for IPv4/IPv6.
- Dependencies: mlx5 flow-table namespace APIs, TTC default destinations, socket address extraction (`inet_sk`, `inet6_sk`), and feature gating through `CONFIG_IPV6`.
- Integration role: shared infrastructure consumed by kTLS RX to bind sockets to hardware steering entries.
- Risks: only TCP is supported; address matching is exact, not prefix-based; table creation assumes device support for `outer_ip_version`; failure to retarget TTC defaults leaves acceleration disabled.
- Study notes: two groups per table: a large exact-match group for socket rules and a final default group that forwards back to the normal TTC destination.
