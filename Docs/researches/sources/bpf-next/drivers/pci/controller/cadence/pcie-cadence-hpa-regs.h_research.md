# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa-regs.h

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa-regs.h`
- Purpose: macro/register definition header for the Cadence HPA register layout.
- Important contents: bank base offsets, HPA LM/AT register definitions, BAR config encodings, outbound/inbound translation fields, PTM control, PHY status/config bits, and normal-message routing constants.
- Dependencies/integration: consumed by HPA-specific code and by the common Cadence header so one `struct cdns_pcie` can serve either register model through `cdns_pcie_reg_offsets`.
- Risks/study notes: HPA field layouts differ materially from LGA, including descriptor bit positions and register-bank addressing. This header is ABI-relevant for any SoC glue populating `cdns_plat_pcie_of_data`.
