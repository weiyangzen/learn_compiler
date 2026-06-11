# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.h`
- Purpose: common kTLS declarations, capability checks, TLS state structs, and exported helper APIs.
- Important symbols: `mlx5e_is_ktls_device()`, `mlx5e_ktls_type_check()`, and per-direction init/cleanup/additional helpers; `struct mlx5e_tls` owns SW stats, workqueue, DEK pool, TX pool, and debugfs.
- Dependencies: Linux TLS headers, mlx5 crypto capability headers, `en.h`, compile-time `CONFIG_MLX5_EN_TLS`.
- Integration role: shared ABI between top-level kTLS code and TX/RX-specific implementations.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP` or no-op; capability checks are conservative and exclude kdump and some subdevice cases.
