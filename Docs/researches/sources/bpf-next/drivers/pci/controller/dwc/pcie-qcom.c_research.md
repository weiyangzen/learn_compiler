# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom.c`
- Purpose: Qualcomm DesignWare root-complex driver covering many IP revisions/SoCs behind a shared `qcom_pcie_ops` abstraction. It handles RC init/deinit, PERST sequencing for downstream ports, ICC/OPP bandwidth voting, PHY and reset orchestration, and a firmware-managed ECAM-only mode.
- Important symbols/configuration: `struct qcom_pcie` holds DWC state plus ports/PERST GPIO lists, ICC paths, and per-SoC config. `struct qcom_pcie_cfg` selects an ops table and quirks like `override_no_snoop`, `firmware_managed`, and `no_l0s`. Revision-specific `ops_*` tables bind resource acquisition and init sequences to DT compatibles in `qcom_pcie_match`.
- Dependencies: Depends on DWC host support, Qualcomm common equalization helpers, PHY framework, regulators, reset bulk APIs, clocks, interconnect, PM OPP, PCI power control helpers, ECAM helpers for firmware-managed mode, and DT child nodes for per-port PHY/PERST parsing.
- Integration role: `qcom_pcie_probe()` chooses between firmware-managed ECAM host bridge setup and full DWC RC setup. Full setup parses optional OPP or ICC bandwidth control, fetches revision-specific resources, discovers ports/PHYs, and calls `dw_pcie_host_init()`. Host init asserts/deasserts PERST, powers PHYs and downstream devices, applies SoC-specific PARF/DBI programming, configures optional SID translation, then hands normal enumeration to the DWC core.
- Risks: This file contains many revision-specific sequences and “working value” delays, so regressions are easy when adding compatibles. There are two performance-control paths (`icc_mem/icc_cpu` vs PM OPP) with mutually exclusive behavior; incorrect DT can silently change power/performance behavior. Port parsing supports both modern child-node layout and legacy binding, which increases compatibility but also complexity.
- Study notes: The resource unions and `qcom_pcie_ops` tables are the structure to follow. `qcom_pcie_icc_opp_update()` shows how link width/speed feeds either interconnect bandwidth or PM OPP votes after link-up.
