# Research: sources/bpf-next/rust/helpers/pci.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/pci.c`
Purpose: Exposes basic PCI identity/resource helpers and optional MSI vector APIs.

Important symbols/configuration: `rust_helper_pci_dev_id`, `pci_resource_start/len`, `dev_is_pci`; IRQ-vector helpers only under `!CONFIG_PCI_MSI`.

Dependencies/integration: Used by Rust PCI drivers.

Risks: The `!CONFIG_PCI_MSI` guard is non-obvious and changes available helpers. Resource access is raw; lifetimes belong to PCI core.

Study notes: The MSI conditional likely exists because some functions are inline/real depending on config.
