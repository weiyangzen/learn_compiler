# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp.c`
- Purpose: PSP offload control plane and flow-steering setup. It initializes RX/TX PSP flow tables and counters, exposes a `psp_dev_ops` implementation, manages encryption keys, and registers/unregisters the netdev with the PSP stack.
- Important symbols:
  - Flow-steering state:
    - `struct mlx5e_psp_fs`, `struct mlx5e_psp_tx`, `struct mlx5e_accel_fs_psp`, `struct mlx5e_accel_fs_psp_prot`, `struct mlx5e_psp_rx_err`.
  - RX steering creation:
    - `accel_psp_fs_rx_err_create_ft()`, `accel_psp_fs_rx_create_ft()`, `accel_psp_fs_rx_ft_get()/put()`.
    - Error FT copies hardware `psp_syndrome` into metadata reg B and counts/drop-classifies failures.
  - TX steering creation: `accel_psp_fs_tx_create_ft_table()` and refcounted `*_ft_get/put()`.
  - PSP device ops: `mlx5e_psp_set_config()`, `mlx5e_psp_rx_spi_alloc()`, `mlx5e_psp_assoc_add()/del()`, `mlx5e_psp_key_rotate()`, `mlx5e_psp_get_stats()`.
  - Device lifecycle: `mlx5e_psp_init()`, `mlx5e_psp_cleanup()`, `mlx5e_psp_register()`, `mlx5e_psp_unregister()`.
- Dependencies:
  - Linux PSP stack (`net/psp.h`, `linux/psp.h`, `struct psp_dev_ops`).
  - mlx5 flow-steering, counters, crypto keys, command interface (`PSP_GEN_SPI`, `PSP_ROTATE_KEY`).
  - `psp.h` for capability gating and stats container.
- Integration role:
  - Builds the hardware steering context that lets datapath PSP WQEs/CQEs work.
  - Registers a `psp_dev` so the kernel PSP stack can request SPIs, add TX keys, rotate keys, and query stats through mlx5.
- Risks:
  - `mlx5e_psp_set_config()` is a placeholder returning success without programming hardware.
  - RX/TX FT lifetime is refcounted; mismatched init/cleanup calls will leak tables or tear them down too early.
  - RX metadata protocol is tightly encoded: bits 31:30 marker, 29:23 syndrome, 22:0 object id/handle assumptions appear across files.
- Study notes:
  - RX path is split into a main decrypt FT and a follow-on error FT so success traffic can forward to the normal TTC destination while failures are counted/dropped.
  - `mlx5e_psp_generate_key_spi()` returns both generated SPI and receive key material from firmware.
