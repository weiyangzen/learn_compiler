# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dbi_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dbi_regs.h`
Purpose: auto-generated register map for PCIe DesignWare-style DBI/configuration space.

Important symbols/configuration: standard PCI config header registers (vendor/device ID, command/status, BARs, MSI/MSI-X capability); PCIe capability/device/link control and status; AER, LTR, vendor-specific and RAS descriptors; Gen3/Gen4/16GT/s link tuning; PHY viewport; margining; event counters; error injection; many Synopsys platform/debug/control registers.

Dependencies: complements `pcie_aux_regs.h` for out-of-band control and `pcie_wrap_regs.h` for wrapper/integration behavior.

Integration role: exposes the internal PCIe config and capability space the driver/firmware can manipulate during initialization or diagnostics, especially when DBI write-disable is relaxed via AUX.

Risks: mixes standard PCIe semantics with vendor-specific DW PCIe control. Code must distinguish true config-space behavior from wrapper-only side effects. Write access to link-training and PHY controls is highly sensitive.

Study notes: useful anchor points are the standard PCIe register names early in the file; later sections trend toward controller-implementation details rather than PCI spec abstractions.
