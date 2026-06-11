# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.h`
- `Purpose:` Pedit header-layout definitions and parser prototype.
- `Key symbols:` `struct pedit_headers`, `struct pedit_headers_action`.
- `Dependencies / integration:` Shared with VLAN-mangle and generic TC pedit parsing.
- `Risks / study notes:` Layout must match how offsets are interpreted in `pedit.c`; any header-structure drift would break offload encoding.
