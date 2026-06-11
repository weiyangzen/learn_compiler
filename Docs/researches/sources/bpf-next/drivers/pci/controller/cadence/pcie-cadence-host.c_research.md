# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host.c`
- Purpose: host-mode support for the original Cadence LGA register model.
- Important symbols: `cdns_pci_map_bus()`, PTM enable/disable, root-port init/deinit, inbound BAR config `cdns_pcie_host_bar_ib_config()`, outbound/inbound translation setup and teardown, `cdns_pcie_host_disable()`, and `cdns_pcie_host_setup()`.
- Dependencies/integration: uses shared host-common logic, generic Cadence helpers, DT properties `vendor-id`/`device-id`, and bridges into `pci_host_probe()`.
- Risks/study notes: `cdns_pcie_host_link_setup()` returns `0` even if `cdns_pcie_host_start_link()` times out, only logging via `dev_dbg`; that is a notable behavior choice because probe can continue after link failure. Teardown explicitly removes the Linux root bus before deprogramming translation/link state.
