# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.h`
- Declares init/cleanup for the PCIe congestion event feature.
- Integration note: unlike some other optional features, this header has no stub ifdefs; support gating happens in `mlx5e_pcie_cong_event_init()` via `mlx5_pcie_cong_event_supported()`.
