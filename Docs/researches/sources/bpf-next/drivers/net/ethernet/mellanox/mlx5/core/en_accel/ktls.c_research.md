# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls.c`
- Purpose: top-level mlx5e kTLS integration for netdevice/TLS offload registration, key creation/destruction, and RX feature enable/disable handling.
- Important symbols: `mlx5_ktls_create_key()/destroy_key()` wrap DEK pool usage; `mlx5e_ktls_build_netdev()` advertises `NETIF_F_HW_TLS_{TX,RX}` and `tlsdev_ops`; `mlx5e_ktls_set_feature_rx()` toggles RX accel flow steering and reopens channels on first enable.
- Dependencies: Linux TLS offload API, DEK crypto helpers, `fs_tcp` acceleration tables, and per-direction TX/RX kTLS helpers defined elsewhere.
- Integration role: control-plane entrypoint from the netdev/TLS stack into mlx5e TLS support.
- Risks: RX capability depends on both hardware support and enough SQ WQEBBs for internal control WQEs; feature toggling can reopen channels; only AES-GCM TLS 1.2 is accepted here.
- Study notes: RX uses a separate flow-steering TCP table created on feature enable; generic kTLS object allocation/cleanup is split across `ktls.c` and per-direction sources.
