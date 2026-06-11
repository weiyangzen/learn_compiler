# Research: sources/bpf-next/drivers/pci/controller/cadence/Makefile

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/Makefile`
- Purpose: build composition for Cadence PCIe core, role libraries, and SoC glue.
- Important contents: composite modules `pcie-cadence-mod`, `pcie-cadence-host-mod`, `pcie-cadence-ep-mod`; plus glue objects `pcie-cadence-plat.o`, `pci-j721e.o`, `pcie-sg2042.o`, `pci-sky1.o`.
- Dependencies/integration: HPA-specific support is baked into the common/host module object lists (`pcie-cadence-hpa.o`, `pcie-cadence-host-hpa.o`), so both LGA and HPA register models live under one family.
- Risks/study notes: the module splits show layering clearly: generic Cadence register helpers, host common policy, then SoC wrappers.
