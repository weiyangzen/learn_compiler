# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.h

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.h`
- Purpose: primary Cadence internal API and shared data model.
- Important symbols: `struct cdns_pcie`, `struct cdns_pcie_rc`, `struct cdns_pcie_ep`, `struct cdns_plat_pcie_of_data`, `struct cdns_pcie_ops`, register-bank enum, accessor inlines, and build-conditional prototypes/stubs for host/EP/HPA helpers.
- Dependencies/integration: centralizes both LGA and HPA register headers, per-platform register-bank offsets, PHY tracking, and role-specific state like `avail_ib_bar`, EP outbound mappings, and quirk flags.
- Risks/study notes: many behaviors are encoded as inline helpers rather than function calls, so this header is operational code, not just declarations. `cdns_reg_bank_to_off()` assumes `pcie->cdns_pcie_reg_offsets` is valid for HPA users; non-HPA users should avoid those helpers.
