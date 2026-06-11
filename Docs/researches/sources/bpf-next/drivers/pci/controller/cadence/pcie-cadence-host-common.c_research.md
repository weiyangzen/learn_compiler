# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-common.c`
- Purpose: shared host-side policy/utilities used by both LGA and HPA Cadence host drivers.
- Important symbols: `bar_max_size[]`, `cdns_pcie_host_wait_for_link()`, `cdns_pcie_retrain()`, `cdns_pcie_host_start_link()`, BAR selection helpers, dma-range sorting, and host inbound BAR mapping orchestration.
- Dependencies/integration: parameterized via callback types from the header, especially `cdns_pcie_host_bar_ib_cfg`, so hardware-specific files provide actual BAR programming while this file handles sizing/splitting policy.
- Risks/study notes: BAR mapping may split a single DMA window across multiple inbound BARs if it does not fit the smallest available BAR. The code sorts `dma_ranges` largest-first, so mapping order is intentional and affects BAR utilization.
