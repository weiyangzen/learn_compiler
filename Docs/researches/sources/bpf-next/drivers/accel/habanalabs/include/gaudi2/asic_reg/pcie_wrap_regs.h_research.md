# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_regs.h`
Purpose: large auto-generated register map for the PCIe wrapper/integration block around the core controller.

Important symbols/configuration: interrupt-generation masks/timers, MSI-X gateway/table, VUART apertures, host-access termination, illegal-LBW request capture, outbound address and LBW gateway windows, P2P routing table and enablement, GIC terminate controls, AXI split and drain machinery, PCIe master-side override knobs (`CACHE/LOCK/PROT/ARUSER/AWUSER/MAX_OUTSTAND`), PHY/core base addresses, PMMU/PSOC integration, ASID modification windows, trace control, and drain fault stamps.

Dependencies: complements `pcie_aux_regs.h`, `pcie_dbi_regs.h`, and `pcie_wrap_special_regs.h`. This is the integration glue rather than pure PCIe-core config.

Integration role: host-side bridge and wrapper control for MSI/MSI-X routing, low-bandwidth gateway access, P2P filtering, AXI drain/recovery, illegal-access trapping, and system integration with PSOC/PMMU.

Risks: very broad blast radius. P2P tables, outbound translations, AXI drain controls, and host termination settings can change host-device visibility and recovery behavior. Many registers look like bring-up or failure-recovery controls rather than routine fast-path programming.

Study notes: mentally separate the wrapper into interrupt/MSI gateway logic, LBW gateway/host-access plumbing, P2P policy, AXI split/drain/recovery, and system-integration controls.
