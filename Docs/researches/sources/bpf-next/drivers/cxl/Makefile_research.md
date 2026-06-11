# Research: sources/bpf-next/drivers/cxl/Makefile

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/Makefile`
Controls CXL object build order: `core/` first, then `cxl_port`, `cxl_acpi`, `cxl_pmem`, `cxl_mem`, and `cxl_pci`, with comments explaining init-order requirements for built-in kernels. This is important integration metadata because CXL discovery depends on root-port/core objects being available before platform and endpoint attach paths run. Study note: the split also mirrors runtime layering from core abstractions to platform discovery to device enumeration.
