# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.h`
Purpose: public header for eswitch-specific IPsec flow-steering helpers with `CONFIG_MLX5_ESWITCH` stubs. It declares RX/TX attribute helpers, modify-header/object-ID functions, and uplink-destination restoration; study note is that the stub side returns `-EINVAL`/no-op, so callers must already understand when eswitch support is compiled out.
