# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-hpa.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-host-hpa.c`
- Purpose: host-mode support for the Cadence HPA register model.
- Important symbols: `cdns_pci_hpa_map_bus()`, HPA-specific host ops, PTM enable, HPA inbound BAR programming, root-port init, outbound config-region creation, address-translation setup, and exported `cdns_pcie_hpa_host_setup()/link_setup()`.
- Dependencies/integration: uses HPA register-bank helpers/macros, shared host-common mapping policy, optional ECAM support, and normal-message windows via `msg_res`.
- Risks/study notes: config access path dynamically reprograms outbound region 0 per access, including bus/devfn fields. HPA inbound BAR encoding differs from LGA, especially `RP_NO_BAR` handling and aperture macros, so mixing the two models would be incorrect.
