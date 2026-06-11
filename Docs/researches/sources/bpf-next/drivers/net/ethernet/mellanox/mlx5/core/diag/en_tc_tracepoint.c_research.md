# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.c`
- Purpose: helper implementation for TC tracepoints, converting flow action IDs into printable strings.
- Key symbols: `put_ids_to_array`, static `FLOWACT2STR` lookup table, `parse_action`.
- Dependencies/integration: paired with `en_tc_tracepoint.h`; uses `trace_seq` APIs and kernel flow action IDs from `NUM_FLOW_ACTIONS`.
- Risks/study notes: unknown action IDs are printed as `UNKNOWN`; trace readability depends on `FLOWACT2STR` staying aligned with kernel flow action enum values.
