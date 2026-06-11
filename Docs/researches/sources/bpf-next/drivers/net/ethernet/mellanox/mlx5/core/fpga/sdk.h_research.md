# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.h

Source group: `group-002566-210b8d9c7df3`
Grouped report: `Docs/researches/groups/group-002566-210b8d9c7df3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.h`
- **Purpose/integration:** External-ish kernel SDK header documenting the Innova FPGA client API: queue sizing, timeout constant, access types, DMA buffer format, connection callbacks, and exported service routines.
- **Key symbols/deps:** Defines `struct mlx5_fpga_dma_entry`, `struct mlx5_fpga_dma_buf` with optional TX completion callback, and `struct mlx5_fpga_conn_attr` with RX callback contract. Prototypes mirror the wrappers in `sdk.c`.
- **Risks/study notes:** The prose says mem read/write return `0` on success, but the implementation returns transferred byte count; client code must treat the actual C behavior as authoritative. The callback contract explicitly allows receive callbacks before `mlx5_fpga_sbu_conn_create()` returns.
