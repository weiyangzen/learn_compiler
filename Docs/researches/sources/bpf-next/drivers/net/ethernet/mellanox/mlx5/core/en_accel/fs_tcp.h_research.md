# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/fs_tcp.h`
- Purpose: public API for the TCP accel flow-steering table.
- Important symbols: create/destroy, add/delete socket rule; stubbed inline no-op versions when `CONFIG_MLX5_EN_TLS` is disabled.
- Dependencies: `en/fs.h`, socket and flow handle types.
- Integration role: lets kTLS code call into socket-steering without depending on implementation details.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP` or no-op, so callers must tolerate feature absence cleanly.
