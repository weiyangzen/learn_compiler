# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.h

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.h`
- Purpose: MACsec offload public header with feature-gated exports and light datapath helpers.
- Important symbols:
  - Control-plane exports: `mlx5e_macsec_build_netdev()`, `mlx5e_macsec_init()`, `mlx5e_macsec_cleanup()`.
  - TX datapath hooks: `mlx5e_macsec_handle_tx_skb()`, `mlx5e_macsec_tx_build_eseg()`.
  - Inline helpers:
    - `mlx5e_macsec_skb_is_offload()`: checks `METADATA_MACSEC`.
    - `mlx5e_macsec_is_rx_flow()`: decodes MACsec metadata marker from CQE.
- Dependencies:
  - `CONFIG_MLX5_MACSEC`, Linux MACsec/metadata headers, `lib/macsec_fs.h`.
- Integration role: lets generic mlx5e TX/RX code recognize MACsec-marked skbs and CQEs and invoke the control/data path helpers only when built/configured.
- Risks:
  - The stubbed-out `#else` path returns “offload disabled” rather than surfacing unsupported use; callers must already have a fallback path.
- Study notes:
  - RX uses CQE metadata marking, TX uses skb metadata destination tagging.
