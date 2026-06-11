# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/Makefile

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/Makefile`
- Purpose: build composition for common Quantenna core and PCIe-specific module.
- Important symbols/config: `ccflags-y` adds local include path; `qtnfmac-objs` lists common objects; `qtnfmac_pcie-objs` lists shared-memory and PCIe implementation objects, with optional `debug.o` under `CONFIG_DEBUG_FS`.
- Dependencies/integration: separates protocol/core from PCIe transport at link time.
- Risks/study notes: useful map for finding transport-specific code not included in this subset.
