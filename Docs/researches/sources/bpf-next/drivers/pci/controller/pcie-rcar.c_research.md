# Research: sources/bpf-next/drivers/pci/controller/pcie-rcar.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rcar.c`
- Purpose: Shared low-level register helpers for R-Car host and endpoint drivers: raw read/write, read-modify-write, link/PHY readiness polling, and generic inbound/outbound mapping programming.
- Important symbols/configuration: `rcar_rmw32()` applies masked subword updates based on `where & 3`. `rcar_pcie_wait_for_phyrdy()` and `rcar_pcie_wait_for_dl()` implement simple polling loops with fixed timeouts. `rcar_pcie_set_outbound()` and `rcar_pcie_set_inbound()` encode the controller’s ATU register programming model.
- Dependencies: Only `pcie-rcar.h`, Linux delay/PCI helpers, and MMIO accessors.
- Integration role: Utility layer used by both `pcie-rcar-host.c` and `pcie-rcar-ep.c`; it centralizes the register encoding that higher layers depend on.
- Risks: `rcar_rmw32()` is a generic RMW helper, so it carries the usual adjacent-RW1C caveat if used on such registers. `rcar_pcie_set_outbound()` computes masks in 128-byte units and assumes resource sizes/power-of-two rounding are valid for hardware expectations.
- Study notes: This is the best place to decode how the host and endpoint drivers translate Linux resources into controller windows.
