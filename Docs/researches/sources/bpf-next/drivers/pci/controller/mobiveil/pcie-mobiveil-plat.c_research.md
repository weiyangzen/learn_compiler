# Research: sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-plat.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-plat.c`
- Purpose: Minimal platform-driver wrapper that allocates a PCI host bridge plus private `struct mobiveil_pcie`, then delegates to common host logic.
- Important symbols: `mobiveil_pcie_probe()` uses `devm_pci_alloc_host_bridge()` with private storage and assigns `pcie->rp.bridge`; OF match only accepts `"mbvl,gpex40-pcie"`.
- Dependencies: Depends entirely on `mobiveil_pcie_host_probe()` from the common Mobiveil host file and standard OF/platform driver infrastructure.
- Integration role: Entry point binding DT device instances to the reusable Mobiveil host implementation.
- Risks: No controller-specific overrides are installed here (`rp.ops`/`ops` remain whatever was preinitialized elsewhere); platform file contributes no remove path because it is `builtin_platform_driver`.
- Study notes: This file is intentionally thin; most behavior lives in `pcie-mobiveil-host.c` and `pcie-mobiveil.c`.
