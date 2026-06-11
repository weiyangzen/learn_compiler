# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.h

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.h`
- **Purpose/integration:** Declares the in-driver FPGA connection object layout and the host-side APIs for creating/destroying a connection and sending buffers.
- **Key symbols/deps:** `struct mlx5_fpga_conn` embeds FPGA QP state (`fpga_qpc/fpga_qpn`), a CQ bundle (`mlx5_cqwq`, `mlx5_core_cq`, tasklet), and a host QP bundle with separate SQ/RQ accounting and backlog list. Depends on mlx5 CQ/QP headers plus local `fpga/core.h`, `fpga/sdk.h`, and `wq.h`.
- **Risks/study notes:** The struct layout exposes concurrency hotspots directly: SQ state is spinlocked, RQ is not, and `active` gates many fast paths. Useful study path is to map each field here to its initializer/teardown sites in `conn.c`.
