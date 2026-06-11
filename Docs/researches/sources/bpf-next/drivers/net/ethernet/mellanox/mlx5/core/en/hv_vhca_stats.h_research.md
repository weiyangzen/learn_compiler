# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.h`
- Tiny feature gate around Hyper-V stats export. When `CONFIG_PCI_HYPERV_INTERFACE` is enabled it exposes real create/destroy APIs; otherwise it compiles to no-op inlines.
- Integration note: callers can invoke unconditionally without sprinkling ifdefs; all behavior differences are pushed into the header.
