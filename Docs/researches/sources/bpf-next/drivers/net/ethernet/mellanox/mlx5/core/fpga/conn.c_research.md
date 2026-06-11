# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.c

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.c`
- **Purpose/integration:** Builds a host-side RC QP/CQ transport to an FPGA sandbox QP, including DMA buffer mapping, send/receive posting, CQ processing, RoCE GID setup, and device-scoped resources (`UAR`, `PD`, `mkey`).
- **Key symbols/deps:** Core entry points are `mlx5_fpga_conn_create()`, `mlx5_fpga_conn_destroy()`, `mlx5_fpga_conn_send()`, plus device init/cleanup. Internally it creates CQ/WQ/QP objects with mlx5 core helpers, mirrors state transitions with an FPGA QP via `mlx5_fpga_*qp*()` from `cmd.c`, and uses callbacks from `sdk.h` for RX/TX completion.
- **Risks/study notes:** Receive posting loop in `mlx5_fpga_conn_connect()` allocates until posting fails, using `-EBUSY` as the natural queue-full stop; backlog flushing in `mlx5_fpga_conn_flush_send_bufs()` does not remove list nodes before callback, so callers should not assume list cleanliness; correctness depends heavily on ordering barriers (`dma_wmb`, `wmb`) and on `qp.active` race handling around CQ/tasklet teardown.
