# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-ep.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-ep.c`
- Purpose: Qualcomm DesignWare PCIe endpoint controller driver. It wires PERST#/WAKE#, Qualcomm PARF/ELBI register programming, runtime PM, PHY/clock/interconnect control, and DWC endpoint lifecycle into a host-driven EP bring-up/shutdown flow.
- Important symbols/configuration: `struct qcom_pcie_ep` is the central state carrier; `struct qcom_pcie_ep_cfg` switches SoC behavior such as `hdma_support`, `override_no_snoop`, `disable_mhi_ram_parity_check`, and `firmware_managed`. Core entry points are `qcom_pcie_perst_deassert()` and `qcom_pcie_perst_assert()`. `pci_ops` exposes `link_up/start_link/stop_link/write_dbi2`; `pci_ep_ops` exposes IRQ raising and EPC features.
- Dependencies: Strongly depends on DWC EP helpers (`dw_pcie_ep_init*`, `dw_pcie_ep_cleanup`, `dw_pcie_ep_linkup/linkdown`), Qualcomm common tuning helpers, GPIO IRQs, runtime PM, PHY, clocks, reset controller, optional ICC path, debugfs, and DT resources (`parf`, `dbi`, `mmio`, optional `qcom,perst-regs` syscon).
- Integration role: Probe allocates a `dw_pcie`, applies optional HDMA settings, initializes DWC EP, installs global and PERST threaded IRQs, and exposes debugfs counters. PERST deassert re-enables resources, reprograms PARF/DBI state, initializes EP registers, sets MHI/MMIO mapping, and enables LTSSM; global IRQ then translates link/BME/PM/D-state events into EPC notifications.
- Risks: PERST-triggered bring-up is highly stateful and error paths are asymmetric. Firmware-managed mode skips local resource enable/disable, so platform correctness depends on firmware ownership being exact. Several register writes are magic hardware sequencing with limited validation. Global IRQ handler uses `if/else if`, so simultaneous status bits would process only the first matching condition.
- Study notes: The file is a good example of a host-driven EP controller where “start_link” only enables PERST IRQ, and real initialization is deferred until host deasserts reset. Debugfs reads transition counters from `mmio`, not `parf`.
