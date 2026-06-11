# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-intel-gw.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-intel-gw.c`
Intel Gateway/LGM RC glue driver with application-register LTSSM control, core/device reset sequencing, endpoint reset GPIO timing, local clock/reset/PHY ownership, and platform-specific L2 shutdown handling via app registers instead of generic PM turn-off messaging. Important pieces are `intel_pcie_host_setup()`, `intel_pcie_wait_l2()`, `intel_pcie_turn_off()`, IRQ mask helpers for `PCIE_APP_IRN*`, and the `reset-assert-ms` device property. Integration-wise it mostly uses generic DWC RC setup after preconditioning the hardware; risks are split responsibility between generic suspend and local suspend logic, manual ATU base override, and dependence on app-side PME/L2 indicators for shutdown correctness.
