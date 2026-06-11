# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-hpa.c`
- Purpose: HPA generic helpers shared across host/other HPA-aware Cadence code.
- Important symbols: `cdns_pcie_hpa_link_up()`, `cdns_pcie_hpa_detect_quiet_min_delay_set()`, `cdns_pcie_hpa_set_outbound_region()`, and `_for_normal_msg()`.
- Dependencies/integration: relies on register-bank-aware accessors and `pcie->is_rc` to decide whether bus/devfn must be explicitly supplied in descriptors.
- Risks/study notes: outbound region sizing rounds up to a power of two and enforces a minimum 256-byte aperture (`nbits >= 8`), which is a hardware programming detail that upper layers implicitly depend on.
