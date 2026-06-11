# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/ah.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/ah.c`
- Purpose: creates/querys mlx4 address vectors for native InfiniBand and RoCE, including special slave-mode setup.
- Key symbols/deps: `create_ib_ah`, `create_iboe_ah`, `mlx4_ib_create_ah`, `mlx4_ib_create_ah_slave`, `mlx4_ib_query_ah`; depends on RDMA AH helpers, GID/L2 lookup helpers, and mlx4 capability bits for supported rates.
- Risks/study notes: RoCE requires GRH and may need L2-field lookup that can fail; static-rate selection walks downward until hardware supports the requested rate, so requested and programmed rates may differ.
