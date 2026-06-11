# Research: sources/bpf-next/arch/arm/mach-mvebu/mvebu-soc-id.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/mvebu-soc-id.c`
Purpose: early SoC ID/revision discovery and later `soc_device` registration for MVEBU. Important symbols: `mvebu_get_soc_id()`, `get_soc_id_by_pci()`, `mvebu_soc_id_init()` (`early_initcall`), `mvebu_soc_device()` (`postcore_initcall`), cached globals `soc_dev_id`, `soc_rev`, `is_id_valid`. Dependencies: DT matching for PCIe nodes, clocks, MMIO, optional `mvebu_system_controller_get_soc_id()`, `sys_soc`. Integration role: provides shared SoC identification before PCI init and exposes it through Linux soc-bus metadata. Risks/study notes: error codes are coarse (`-ENOMEM` used for several non-allocation failures); clock references are intentionally leaked when PCI should stay configured; `kasprintf()` results are not validated before registration.
