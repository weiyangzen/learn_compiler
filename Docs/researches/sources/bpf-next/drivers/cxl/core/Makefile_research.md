# Research: sources/bpf-next/drivers/cxl/core/Makefile

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/core/Makefile`
Defines the internal composition of `cxl_core.o`, including always-built pieces like `port`, `pmem`, `regs`, `memdev`, `mbox`, `pci`, `hdm`, `pmu`, `cdat`, plus feature-gated region, MCE, features, EDAC, RAS, and ATL objects. It also exports include paths for the parent `drivers/cxl` tree and tracing-specific flags. Study note: `atl.o` only builds under `CONFIG_CXL_ATL`, so the PRM translation logic is optional and AMD-specific.
