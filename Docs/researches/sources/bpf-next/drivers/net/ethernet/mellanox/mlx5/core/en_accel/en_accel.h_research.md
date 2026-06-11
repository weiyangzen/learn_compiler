# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/en_accel.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/en_accel.h`
- Purpose: umbrella header for mlx5e acceleration features on TX/RX, combining TLS, IPsec, PSP, MACsec, and GENEVE-specific tunnel checksum/swapoffload handling.
- Important symbols: `mlx5e_accel_tx_begin()/ids_len()/eseg()/finish()` wrap per-packet offload preparation and WQE finalization; `mlx5_geneve_tx_allowed()` and `mlx5e_tx_tunnel_accel()` encode GENEVE SWP programming; `mlx5e_accel_init_rx/tx()` and cleanup variants initialize feature subsystems.
- Dependencies: many accel submodules (`ipsec_rxtx.h`, `ktls*.h`, `psp*.h`, `macsec.h`), skb tunnel helpers, and compile-time `CONFIG_*` gates.
- Integration role: this header is the generic TX/RX offload orchestration layer used by core packet send/receive code.
- Risks: ordering matters because some handlers may emit WQEs or modify packet/WQE layout; compile-time feature matrices can change behavior drastically; tunnel SWP setup is conditional on protocol parsing succeeding.
- Study notes: `MLX5E_ACCEL_ESEG_LEN` defines which part of `eth_seg` is owned by acceleration logic, useful when tracking overlap with generic TX formatting.
