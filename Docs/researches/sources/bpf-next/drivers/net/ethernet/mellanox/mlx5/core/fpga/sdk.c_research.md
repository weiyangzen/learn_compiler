# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.c`
- **Purpose/integration:** Thin exported SDK shim for in-kernel FPGA clients. It exposes connection creation/send/destroy plus memory read/write and SBU-capability retrieval on top of lower-level `conn.c` and `cmd.c`.
- **Key symbols/deps:** `mlx5_fpga_sbu_conn_*` are straight wrappers; `mlx5_fpga_mem_read_i2c()` / `_write_i2c()` chunk transfers by `MLX5_FPGA_ACCESS_REG_SIZE_MAX` and call `mlx5_fpga_access_reg()`. Only `MLX5_FPGA_ACCESS_TYPE_I2C` is implemented.
- **Risks/study notes:** `mlx5_fpga_mem_read()/write()` return `size` on success, not `0`, despite some header comments saying otherwise; unsupported access types hard-fail with `-EACCES`, so “DONTCARE” is only an alias for I2C here.
