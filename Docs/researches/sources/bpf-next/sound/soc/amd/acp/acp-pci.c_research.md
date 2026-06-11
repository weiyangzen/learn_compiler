# Research: sources/bpf-next/sound/soc/amd/acp/acp-pci.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-pci.c`
- Purpose: generic PCI front-end for legacy ACP devices; it selects the revision-specific backend, initializes ACP HW, requests the IRQ, creates platform children, and seeds machine selection.
- Important symbols: `irq_handler()` delegates to `chip->acp_hw_ops->irq`; `create_acp_platform_devs()` registers the ACP DMA platform device and optional `dmic-codec`; `acp_pci_probe()` chooses Renoir/Rembrandt/ACP63/ACP70 resources and machine tables from `pci->revision`.
- Dependencies/integration: depends on `snd_amd_acp_find_config()`, revision-specific `*_hw_ops_init`, `check_acp_config()`, and `acp_machine_select()` from the wider ACP stack.
- Risks: probe only accepts `FLAG_AMD_LEGACY` / `FLAG_AMD_LEGACY_ONLY_DMIC`, so SOF/SDW flows are intentionally excluded here; `acp_pci_remove()` unregisters child devices but does not visibly release PCI regions or disable the PCI device after `pci_request_regions()`/`pci_enable_device()`.
- Study notes: `chip` is the cross-layer object passed down as platform data to ACP DMA drivers and kept as PCI `drvdata` for later runtime PM and resume paths.
