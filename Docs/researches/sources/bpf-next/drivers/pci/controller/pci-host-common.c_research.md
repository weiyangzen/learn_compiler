# Research: sources/bpf-next/drivers/pci/controller/pci-host-common.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-host-common.c`
- Purpose: Reusable library for simple ECAM/CAM host controllers that only need standard `pci_host_probe()` wiring around `pci_ecam_create()`.
- Important symbols: `pci_host_common_ecam_create()` resolves `reg` and bus-range resources, creates `struct pci_config_window`, and registers a devm cleanup action; `pci_host_common_init()` binds the ECAM window and `pci_ecam_ops` into a host bridge and marks `bridge->msi_domain = true`; `pci_host_common_probe()` fetches ops from OF match data.
- Dependencies: Requires OF `reg` plus bus resource in `bridge->windows`, and a `struct pci_ecam_ops` provider.
- Integration role: Common plumbing used by generic host-controller drivers like `pci-host-generic.c`.
- Risks: Strict dependency on correctly populated DT resources; no custom quirk handling beyond what the supplied `pci_ecam_ops` provides.
- Study notes: This file is infrastructure, not hardware-specific logic. The key extension point is the `pci_ecam_ops` object supplied by match data.
