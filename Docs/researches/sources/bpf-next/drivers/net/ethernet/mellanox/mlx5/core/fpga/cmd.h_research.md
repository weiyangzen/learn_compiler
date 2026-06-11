# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.h

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.h`
- **Purpose/integration:** Public internal header for FPGA command-side enums, status/query structs, QP field selectors, and exported helper prototypes used by higher FPGA core/connection layers.
- **Key symbols/deps:** Declares FPGA IDs/images/status enums, `struct mlx5_fpga_query`, `struct mlx5_fpga_qp_counters`, and command entry points like `mlx5_fpga_create_qp()` / `mlx5_fpga_access_reg()`. Depends only on `linux/mlx5/driver.h` types.
- **Risks/study notes:** This file is effectively the contract between `core.c`, `conn.c`, and `sdk.c`; enum values must match firmware expectations exactly, especially `mlx5_fpga_status` and QP field masks.
