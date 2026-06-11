# Research: sources/bpf-next/drivers/pci/controller/cadence/Kconfig

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/Kconfig`
- Purpose: Cadence PCIe IP family menu, separating common core, host/EP roles, generic platform glue, and SoC-specific wrappers.
- Important configuration: `PCIE_CADENCE`, role helpers `PCIE_CADENCE_HOST`/`EP`, generic `PCIE_CADENCE_PLAT_*`, and SoC glue options `PCI_SKY1_HOST`, `PCIE_SG2042_HOST`, `PCI_J721E_HOST`, `PCI_J721E_EP`.
- Dependencies/integration: host/EP options select the shared Cadence role libraries; SoC drivers layer extra dependencies like `PCI_ECAM`, `OF`, `PCI_ENDPOINT`, or architecture gates.
- Risks/study notes: `PCI_J721E` is a shared umbrella selected by host/EP leaf symbols, which explains why the source can compile both paths with `IS_ENABLED()` checks.
