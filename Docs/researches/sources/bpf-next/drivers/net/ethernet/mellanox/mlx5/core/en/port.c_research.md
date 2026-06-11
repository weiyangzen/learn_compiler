# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.c`
- Assorted Ethernet port register helpers: query/set PTYS/autoneg, derive link speed, query/set PBMC/SBPR/SBCM/PPTB port buffer registers, and get/set FEC configuration via PPLM.
- The FEC portion is the most complex: it maps per-link-mode admin/capability fields across many speed families, remaps generic RS policy to speed-specific encodings, and applies only supported policies. Risks: register field coverage must stay aligned with firmware definitions, legacy-vs-extended PTYS fallback affects link speed reporting, and several helpers allocate temporary command buffers on each call.
