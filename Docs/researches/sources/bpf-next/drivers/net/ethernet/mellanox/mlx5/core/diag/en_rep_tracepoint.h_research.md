# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_rep_tracepoint.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_rep_tracepoint.h`
- Purpose: tracepoint definition for representor neighbor updates.
- Key symbols: `TRACE_EVENT(mlx5e_rep_neigh_update)` records netdev name, MAC, IPv4/IPv6 destination, and connectivity flag.
- Dependencies/integration: depends on `en_rep.h` types, AF_INET/AF_INET6 address handling, and tracepoint macros.
- Risks/study notes: both IPv4 and IPv6 fields are always present in the trace entry, with IPv4 mapped into IPv6 for printing convenience.
