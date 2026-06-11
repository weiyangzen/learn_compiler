# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.c`
- **Purpose/integration:** Low-level command/register wrapper layer for FPGA/Innova support. It exposes register access (`FPGA_ACCESS_REG`, `FPGA_CAP`, `FPGA_CTRL`) plus FPGA-specific QP lifecycle and counter queries.
- **Key symbols/deps:** `mlx5_fpga_access_reg()` enforces 4-byte alignment and `MLX5_FPGA_ACCESS_REG_SIZE_MAX`; `mlx5_fpga_sbu_caps()` walks extended caps memory in register-sized chunks; QP helpers build IFC command payloads with `MLX5_SET/GET` and call `mlx5_cmd_exec_*`.
- **Risks/study notes:** The SBU caps loop uses pointer arithmetic on `void *caps`, which is a GNU C extension; error logging is informative but most APIs return first failure without rollback; ABI coupling is tight to firmware IFC layouts, so these helpers are binary-tooling sensitive.
