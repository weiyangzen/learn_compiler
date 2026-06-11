# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.h`
- Purpose: Hyper-V helper declarations behind a config gate.
- Key symbols: read/write config and invalidate register/unregister prototypes.
- Dependencies/integration/risks: there are no fallback stubs here, so users must build-guard includes/calls with `CONFIG_PCI_HYPERV_INTERFACE` transitively.
