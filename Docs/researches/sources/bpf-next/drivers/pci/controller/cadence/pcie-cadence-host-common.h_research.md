# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.h

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.h`
- Purpose: declarations for Cadence host shared logic and callback types.
- Important symbols: `bar_max_size[]`, `cdns_pcie_host_bar_ib_cfg`, `cdns_pcie_linkup_func`, and prototypes for link-wait/retrain/BAR-selection/dma-range mapping helpers.
- Dependencies/integration: consumed by both `pcie-cadence-host.c` and `pcie-cadence-host-hpa.c`, keeping hardware-independent host policy separate from register programming.
- Risks/study notes: `cdns_pcie_host_bar_ib_config()` is only declared here; the actual implementation lives in the LGA host file, while HPA provides its own similarly shaped static helper.
