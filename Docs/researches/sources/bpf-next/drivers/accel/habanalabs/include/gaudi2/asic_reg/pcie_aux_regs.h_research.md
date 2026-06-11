# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_aux_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_aux_regs.h`
Purpose: auto-generated MMIO map for the PCIe auxiliary control block.

Important symbols/configuration: APB timeout and SW general-purpose registers; PHY init; BAR start/limit programming; bus-master/memory-space enables; Max Read Request/Max Payload/ExtTag/RCB controls; hot-plug and FLR-related controls; LTSSM and PM state/status; DBI access helpers; extensive diagnostic status buses; RAS descriptor info; PERST and PHY reset related controls.

Dependencies: complements `pcie_dbi_regs.h` and `pcie_wrap_regs.h`; represents operational control/status around the PCIe core rather than standard config-space layout.

Integration role: likely used during PCIe bring-up, reset sequencing, BAR/window setup, power management, FLR handling, and health diagnostics.

Risks: these registers control fundamental enumeration/link behavior. Misprogramming BARs, link state, or bus-master enables can break host access entirely. Many control bits correspond to hardware state machines not explained in this header.

Study notes: separate “bring-up/config” registers from “status/diagnostics” registers. DBI-related helpers here probably exist to mediate access to the config-space-style registers in `pcie_dbi_regs.h`.
