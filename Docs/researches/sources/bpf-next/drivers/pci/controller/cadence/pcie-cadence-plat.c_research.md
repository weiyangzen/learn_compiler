# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-plat.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-plat.c`
- Purpose: generic Cadence platform-bus glue for either host or endpoint mode.
- Important symbols: `struct cdns_plat_pcie`, `cdns_plat_cpu_addr_fixup()`, `cdns_plat_pcie_probe()`, `cdns_plat_pcie_shutdown()`, and DT match data distinguishing `"cdns,cdns-pcie-host"` vs `"cdns,cdns-pcie-ep"`.
- Dependencies/integration: delegates nearly everything to generic Cadence host/EP setup after allocating the right wrapper object, initializing PHYs, and enabling runtime PM.
- Risks/study notes: the error path returns `0` after cleanup rather than propagating `ret`, which is unusual and worth verifying against expected probe semantics. CPU-to-bus address fixup masks to `0x0FFFFFFF`, so platform address translation is non-identity by design.
