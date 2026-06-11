# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.h`
- `Purpose:` Internal-port API and build-time stubs.
- `Key symbols:` `enum mlx5e_tc_int_port_type`, getters for metadata and flow source, init/cleanup/get/put/forward functions.
- `Dependencies / integration:` Consumers are TC action code and packet restore paths.
- `Risks / study notes:` In `!CONFIG_MLX5_CLS_ACT` builds, only a subset of stubbed helpers is visible here; callers must compile-conditionally avoid missing APIs from this subset.
