# Research: sources/bpf-next/drivers/pci/controller/cadence/pci-j721e.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pci-j721e.c`
- Purpose: TI J721E/J7200/AM64/J784S4/J722S Cadence-based wrapper supporting both root-complex and endpoint modes.
- Important symbols: `struct j721e_pcie`, `struct j721e_pcie_data`, `j721e_pcie_ctrl_init()`, custom root-bus config ops (`cdns_ti_pcie_config_read/write`), runtime link ops, linkdown IRQ handling, and the `of_device_id` table that encodes SoC quirks.
- Dependencies/integration: wraps Cadence core structs `cdns_pcie_rc`/`cdns_pcie_ep`, programs TI syscon strap registers through `regmap`, manages PHY/clock/reset GPIO/runtime PM, and dispatches into `cdns_pcie_host_setup()` or `cdns_pcie_ep_setup()`.
- Risks/study notes: root-bus config space sometimes forces 32-bit RMW access because some variants disallow byte access. Power sequencing is critical: `j721e_pcie_ctrl_init()` intentionally powers the controller off before changing strap-derived mode/speed/lane settings, then powers it back on.
