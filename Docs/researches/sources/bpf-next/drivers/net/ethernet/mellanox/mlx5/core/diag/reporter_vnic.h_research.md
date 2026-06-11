# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.h`
- Purpose: exported interface for the vNIC health reporter.
- Key symbols: create/destroy prototypes and shared `mlx5_reporter_vnic_diagnose_counters`.
- Dependencies/integration: included by code wiring health reporters into device bring-up/teardown.
- Risks/study notes: header is minimal; all policy and error handling lives in the C file.
