# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.h`
- Purpose: declarations and config gating for ECPF helpers.
- Key symbols: `MLX5_ECPU_BIT_NUM`, prototypes for read/init/cleanup and host PF HCA commands, plus stubbed inline no-op versions when `CONFIG_MLX5_ESWITCH` is disabled.
- Dependencies/integration: centralizes compile-time optionality.
- Risks/study notes: callers can invoke helpers unconditionally because non-eswitch builds compile to safe stubs.
